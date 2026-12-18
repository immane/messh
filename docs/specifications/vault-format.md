# Vault Format Specification (v1)

## 1. Overview

The vault consists of two artifacts:

1. `vault.mvh` — a UTF-8 JSON envelope containing KDF parameters, wrapped Vault Master Key (VMK),
   optional recovery wrap metadata, and format/generation information. Contains no plaintext
   secrets.
2. `vault_records` rows in SQLite — individually encrypted records whose AEAD AAD binds their
   metadata columns and vault id.

Byte-level details below are normative for format version 1. All binary values in JSON are standard
Base64 (RFC 4648, with padding).

## 2. `vault.mvh` Envelope

```json
{
  "format": "messh-vault",
  "version": 1,
  "vault_id": "0190c9c4-4b5e-7c3a-9f1e-6a2b3c4d5e6f",
  "generation": 1,
  "created_at": "2026-01-01T00:00:00.000Z",
  "updated_at": "2026-01-01T00:00:00.000Z",
  "kdf": {
    "algorithm": "argon2id",
    "version": 19,
    "salt": "base64(16 bytes)",
    "memory_kib": 65536,
    "iterations": 3,
    "parallelism": 1
  },
  "master_key": {
    "algorithm": "xchacha20poly1305",
    "nonce": "base64(24 bytes)",
    "ciphertext": "base64(48 bytes)"
  },
  "recovery": {
    "id": "0190c9c4-6c1a-7d2b-8e3f-7b3c4d5e6f70",
    "algorithm": "xchacha20poly1305",
    "nonce": "base64(24 bytes)",
    "ciphertext": "base64(48 bytes)",
    "created_at": "2026-01-01T00:00:00.000Z"
  }
}
```

Fields:

- `format`: literal `"messh-vault"`.
- `version`: integer `1`; unknown major version fails with `vault_unsupported_version` without
  modifying the file.
- `vault_id`: UUIDv7 string; unique per vault; used as HKDF salt and AAD binding.
- `generation`: integer starting at 1; incremented on every rewrap/rewrite (password change,
  recovery update, key rotation header swap). Used in master key AAD.
- `kdf`: Argon2id parameters used to derive the KEK from the master password.
  - `salt`: 16 random bytes (base64).
  - `memory_kib`: integer; default 65536; validation bounds (for example 8192–1048576) reject
    abusive values without running KDF.
  - `iterations`: integer; default 3; bounds (1–16).
  - `parallelism`: integer; default 1; bounds (1–16).
  - `version`: Argon2 version (19 = 0x13).
- `master_key`: XChaCha20-Poly1305 wrapping of the 32-byte VMK.
  - `nonce`: 24 random bytes.
  - `ciphertext`: 32-byte VMK + 16-byte tag = 48 bytes.
  - AAD (canonical UTF-8): `"messh-vault-key-v1\n" + vault_id + "\n" + generation`.
- `recovery`: `null` or object:
  - `id`: UUIDv7; included in AAD and recovery-key HKDF salt/context.
  - Wrapping key: `HKDF-SHA256(ikm = recovery_key_32_bytes, salt = vault_id_bytes, info = "messh-vault-recovery-key-v1")` → 32 bytes.
  - `nonce`, `ciphertext`: as above for VMK.
  - AAD: `"messh-vault-recovery-v1\n" + vault_id + "\n" + recovery.id`.
  - Recovery key is replaced (new id/key) on password recovery or regenerate; old key becomes
    invalid.

### Atomic Write

Write to `vault.mvh.tmp` in the same directory with mode 0600, fsync file, rename over
`vault.mvh`, fsync directory where supported. On failure, leave existing `vault.mvh` untouched and
remove temp file.

## 3. Key Derivation and Subkeys

- `KEK = Argon2id(password = UTF-8 master password, salt = kdf.salt, m_cost = memory_kib,
  t_cost = iterations, p_cost = parallelism, output_len = 32, version = kdf.version)`.
- `VMK = XChaCha20-Poly1305.open(key = KEK, nonce = master_key.nonce, ciphertext =
  master_key.ciphertext, aad = master key AAD)` (raw 32 bytes).
- Subkeys: `HKDF-SHA256(ikm = VMK, salt = vault_id bytes, info = context)` output 32 bytes, where
  context is:
  - record encryption: `"messh/vault/v1/record"`
  - sync object encryption: `"messh/sync/v1/object"`
  - sync manifest/head encryption: `"messh/sync/v1/manifest"`
- No other use of VMK directly for data encryption.

## 4. Record Encryption and Storage

Each secret record is encrypted independently and stored in `vault_records`:
`(id, record_type, schema_version, key_generation, nonce, ciphertext, created_at, updated_at, deleted_at)`.

- `nonce`: 24 random bytes (BLOB in SQLite; base64 if exported).
- `ciphertext`: XChaCha20-Poly1305 of UTF-8 JSON plaintext under the record key.
- AAD (canonical UTF-8):
  `"messh-record-v1\n" + vault_id + "\n" + record_id + "\n" + record_type + "\n" + revision + "\n" + schema_version`.
  Here `revision` is the record/entity revision bound at encryption time (stored in the owning
  entity's `revision` and/or record metadata; sync exports preserve it).
- `key_generation`: matches the vault generation used to derive keys; supports rotation journaling.

Plaintext schema examples (JSON objects, UTF-8, schema_version 1):

```json
// record_type = "host_password"
{ "password": "..." }

// record_type = "identity_private_key"
{ "format": "openssh", "private_key": "-----BEGIN OPENSSH PRIVATE KEY-----\n...", "passphrase": "optional", "comment": "optional" }

// record_type = "identity_public_metadata"
{ "comment": "optional non-secret" }

// record_type = "sync_provider_credentials"
{ "token": "...", "refresh_token": "...", "expires_at": "RFC3339 or null", "extra": {} }
```

Record types are extensible; unknown record types are preserved on migration/export and only
decrypted by code that understands them. Decryption failures return `vault_record_corrupted`
without attempting fallback formats.

## 5. Recovery Key Encoding

- Raw key: 32 random bytes from OS CSPRNG.
- Encoding (version `mr1`): Crockford Base32 (alphabet `0123456789ABCDEFGHJKMNPQRSTVWXYZ`,
  case-insensitive on input, `I/L`→`1`, `O`→`0` normalization) of 32 key bytes followed by the
  first 2 bytes of `SHA-256(key)` as checksum → 34 bytes → 55 Base32 characters padded to 56.
- Display format: `mr1-XXXX-XXXX-...` groups of 4 characters (14 groups), shown once with copy/save
  guidance. Parsing strips hyphens/spaces, validates prefix and checksum.
- Recovery wrap uses HKDF as defined in §2; no Argon2id needed due to 256-bit entropy. AAD binds
  vault id and recovery id.

## 6. Password Change vs. Key Rotation

### Password Change

1. Verify current password (derive KEK, unwrap VMK) or valid recovery context.
2. Generate new salt and wrapping nonce; derive new KEK with current recommended parameters.
3. Rewrap the same VMK; increment `generation`; update `updated_at`; atomically replace
   `vault.mvh`.
4. Recovery wrap may remain valid (same VMK) unless regenerated explicitly.

### Key Rotation

1. Requires unlocked vault and explicit confirmation; backup recommended.
2. Generate `VMK_new` and new salt/wrap; create rotation journal (state stored in DB/marker).
3. For every non-deleted and deleted `vault_records` row, encrypt plaintext under
   `VMK_new`-derived record key (new nonce, same AAD fields, `key_generation = new generation`).
   Batches commit transactionally; crash leaves old header valid and partial new-generation rows
   identifiable and resumable/rollbackable.
4. Update sync keys derived from `VMK_new`; upload new sync objects and head/manifest as needed
   after rotation (documented impact on other devices).
5. Atomically write new `vault.mvh` with re-wrapped `VMK_new` (and new recovery wrap if present);
   purge old-generation rows after header swap and verification.
6. On failure before header swap, roll back new-generation rows and keep old header/keys.

## 7. Envelope and Record Migration

- Format version upgrades write a new envelope only after successfully validating/unlocking old
  data; the old file is preserved as a recoverable backup until the new file is verified.
- Record `schema_version` upgrades decrypt with old AAD/plaintext schema and re-encrypt with new
  schema/version atomically per record and batch.
- Migrations are tested from every prior released fixture; downgrade is unsupported and fails
  safely.

## 8. Backup Archive Format (`messh-backup`, version 1)

Encrypted archive structure (JSON container; no compression by default):

```json
{
  "format": "messh-backup",
  "version": 1,
  "kdf": {
    "algorithm": "argon2id",
    "version": 19,
    "salt": "base64(16)",
    "memory_kib": 65536,
    "iterations": 3,
    "parallelism": 1
  },
  "cipher": {
    "algorithm": "xchacha20poly1305",
    "nonce": "base64(24)",
    "ciphertext": "base64(...)"
  }
}
```

- Backup key: Argon2id(backup_passphrase, fresh salt) → 32 bytes.
- AAD: `"messh-backup-v1"` (format/version context).
- Plaintext archive (before encryption): JSON:
  ```json
  {
    "format": "messh-backup-content",
    "version": 1,
    "exported_at": "RFC3339",
    "vault_envelope": { /* vault.mvh JSON */ },
    "vault_records": [ /* id, record_type, schema_version, key_generation, nonce, ciphertext, revision metadata, timestamps */ ],
    "non_secret_settings": { /* selected settings */ },
    "schema_version": 1
  }
  ```
- Backup contains the vault envelope (wrapped VMK with KDF metadata and recovery wrap) and
  encrypted records; restoring requires the backup passphrase to decrypt the archive. If the
  original master password is unknown, the restored vault is still locked under that password
  unless the recovery key is also available; backup does not reset the master password by itself.
- Backup never contains plaintext secrets; provider OAuth tokens are encrypted records only if
  included by policy — default backup excludes provider credential records (documented) to reduce
  exposure; vault backup may optionally include them with explicit flag.
- Restore validates format/version, decrypts, validates record metadata, applies through
  migrations, and requires confirmation before replacing existing state (with safety backup).

## 9. Limits and Validation

- JSON envelope max size 64 KiB; record ciphertext max size 1 MiB (large keys/data bounded);
  backup archive max streamed size configurable, streamed to disk rather than buffered fully in
  memory.
- Strict parsing rejects duplicate JSON keys, unknown critical fields with future version, invalid
  base64 lengths, nonce/tag length errors, and out-of-range KDF parameters.
- No secret values appear in error messages/logs.

## 10. Test Vectors and Fixtures

Tests include deterministic parameter fixtures (test-only low-cost Argon2id settings clearly marked
non-production) for:

- Envelope serialization/parse round trip and rejection of tampered fields.
- Unlock with known password, wrong password, corrupted ciphertext/nonce/AAD/generation.
- Recovery key encode/decode/checksum and wrap/unwrap; invalidation after regeneration.
- Record encrypt/decrypt with AAD fields; tamper each field fails.
- Password change preserves VMK/records; key rotation re-encrypts and resumes/rolls back.
- Backup create/restore, wrong passphrase/truncation/tamper failures.
- Migration from version fixtures where released.
