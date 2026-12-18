# Vault Architecture

## 1. Goals

- Keep all sensitive credentials encrypted at rest and unavailable to frontends and extensions.
- Work fully offline and independently of synchronization.
- Make password changes cheap (rewrap the Vault Master Key) and key rotation explicit.
- Support recovery keys, backups, format migration, KDF upgrades, and optional OS keychain unlock.
- Never log or expose raw secrets.

## 2. Key Hierarchy

```text
Master password ──Argon2id(salt, params)──► KEK (32 bytes)
                                              │ XChaCha20-Poly1305 unwrap
                                              ▼
Recovery key (32 random bytes) ──HKDF──► RK ──► Vault Master Key (VMK, 32 random bytes)
                                              │
                      ┌───────────────────────┼─────────────────────────┐
                      ▼                       ▼                         ▼
   HKDF "messh/vault/v1/record"   HKDF "messh/sync/v1/object"   HKDF "messh/sync/v1/manifest"
            record key                      object key                  manifest key
```

- **VMK:** generated with OS CSPRNG (`getrandom`) at vault creation; never derived from a password.
- **KEK:** derived from the master password using Argon2id (salt ≥16 random bytes; default
  parameters 64 MiB memory, 3 iterations, 1 lane; calibrated upward where hardware permits).
- **Wrapping:** VMK is encrypted with XChaCha20-Poly1305 using a random 24-byte nonce and
  context-bound AAD.
- **Subkeys:** derived with HKDF-SHA256 from VMK using the vault id as salt and distinct info
  strings. Separating keys per purpose prevents cross-protocol ciphertext reuse.
- **Records:** each encrypted independently with a unique random 24-byte nonce and AAD binding
  vault id, record id, record type, revision, and schema version.
- **Recovery key:** 32 random bytes shown once as Base32/grouped text with a checksum. Its wrapping
  key is derived with HKDF-SHA256 (high-entropy input) and uses a distinct AAD context.

Exact envelope encoding is specified in [../specifications/vault-format.md](../specifications/vault-format.md).

## 3. Vault States

| State | Meaning | Allowed operations |
| --- | --- | --- |
| `Uninitialized` | No `vault.mvh` exists | Create vault |
| `Locked` | Header loaded; VMK not in memory | Unlock (password/recovery/keychain), status, backup metadata |
| `Unlocked` | VMK in locked memory | Decrypt/encrypt records, connect, vault management |
| `Corrupted` | Header cannot be parsed/validated | Restore from backup; read-only diagnostics |

State is per core process; the daemon is authoritative when running.

## 4. Operations

### Create

1. Reject if vault exists (never overwrite without explicit restore flow).
2. Validate password policy (minimum length/strength warning or block per config; default requires a
   non-trivial password and explicitly warns about no recovery without recovery key).
3. Generate vault id (UUIDv7), VMK, Argon2id salt, wrapping nonce; derive KEK; wrap VMK.
4. Generate recovery key and wrap VMK under it; return recovery key once to the UI/CLI.
5. Serialize envelope, write atomically to `vault.mvh.tmp` (0600), fsync, rename, fsync directory
   where supported.
6. Initialize vault metadata and audit entry. Enter `Unlocked` in memory if requested.

### Unlock

1. Read and validate envelope (format, version, parameters within safe bounds to avoid resource
   exhaustion; reject extreme KDF params above configured maxima).
2. Derive KEK with stored KDF parameters; attempt AEAD unwrap of VMK.
3. On failure return `vault_invalid_password` without indicating which field failed; apply failure
   backoff (for example delay 250 ms doubling to 5 s after repeated failures, reset on success;
   local UX protection, not a cryptographic guarantee).
4. On success hold VMK in memory locking pages where practical (`mlock`/`VirtualLock` best effort),
   zeroize on lock, emit event.
5. Keychain unlock (if enabled): retrieve stored wrapped/unwrapped VMK material according to
   platform capabilities; failures fall back to password without modifying vault.

### Lock

Explicit lock, auto-lock timeout, OS suspend (where detectable), daemon shutdown. Zeroize VMK and
derived keys, drop decrypted secret caches, cancel pending secret-dependent operations, emit
`vault.locked`. Existing SSH sessions continue because they no longer need the vault. Lock is
idempotent.

### Change Master Password

1. Require current password (or valid recovery key/keychain-unlocked state with re-auth policy).
2. Derive new KEK with a fresh salt and current recommended Argon2id parameters.
3. Rewrap the same VMK; increment envelope `generation`; atomically replace `vault.mvh`.
4. Existing records and sync keys remain valid. Rotate/regenerate recovery key optionally and
   notify user that old recovery key remains valid until replaced/invalidated.
5. Audit the change without password data.

### Recover with Recovery Key

1. Unwrap VMK using recovery key.
2. Require setting a new master password; rewrap VMK with new KEK/salt.
3. Generate a new recovery key and invalidate the old one (replace envelope recovery field).
4. Audit the recovery event.

### Key Rotation

Password change is **not** key rotation. Rotation:

1. Require unlock and explicit confirmation; recommend backup.
2. Generate new VMK2 and new wrapping material with current KDF parameters.
3. Re-encrypt all vault records (and derive new sync keys) under VMK2 using a resumable journal:
   records are tagged with key generation; batches commit transactionally; the new header is written
   atomically only after all records are converted; old generation rows are then purged and old
   wrapped keys removed.
4. Sync impact: remote objects encrypted with old sync keys remain unreadable to other devices
   until they are re-enrolled with VMK2; remote data under the new keys must be uploaded; old remote
   ciphertext may remain and should be cleaned per provider/GC. Document clearly in UI and
   [../architecture/synchronization.md](../architecture/synchronization.md).
5. On crash mid-rotation, startup detects journal state, resumes or rolls back to old generation
   using the still-intact old header.

### Backup and Restore

- `messh vault backup --output <file>`: prompts for a backup passphrase (never CLI arg). Produces
  an encrypted archive containing vault envelope metadata (wrapped VMK + KDF/recovery metadata? The
  backup contains the vault header, so the backup passphrase alone protects everything), encrypted
  records, and non-sensitive config. Format versioned (`messh-backup` v1).
- Backup encryption: fresh Argon2id salt + KEK → XChaCha20-Poly1305 over the archive plaintext with
  independent nonce and AAD; no dependency on the vault password remaining known.
- Restore: verify format/version, decrypt, validate record envelope metadata/AEAD, then apply into
  an empty/confirmed local state via migrations. Restoring over existing data requires explicit
  confirmation and first creates a safety backup.
- Backup/restore never include plaintext secrets or provider OAuth tokens in the archive header.

## 5. Secret Access API

- Frontends never receive raw private keys or passwords. They receive metadata (fingerprint,
  algorithm, comment, boolean has_passphrase) and can perform actions (connect, import key, change
  passphrase) through typed commands.
- The SSH engine receives a short-lived secret handle or decrypted bytes only inside the connection
  setup path, never serialized into events or errors.
- Extensions never receive secret material. Capability APIs expose only authorized operations (for
  example request an exec channel, not retrieve a key).
- Clipboard export of public keys is allowed; exporting a private key requires explicit unlock,
  explicit user confirmation, audit entry, and is only possible for exportable software keys.
  Non-exportable/hardware/agent identities cannot be exported.

## 6. OS Keychain Integration

- Optional setting `security.keychain_unlock` (default off or opt-in during setup).
- Abstraction trait with implementations for macOS Keychain, Windows Credential Manager, and Linux
  Secret Service; unavailable/headless environments degrade gracefully.
- Store either the VMK or a wrapping secret in the OS keychain protected by the OS user session;
  document that keychain unlock weakens protection to the OS account boundary.
- Removing keychain entry is possible through settings; vault password always remains a fallback.
- Failures (locked keychain, denied access) never delete vault data or loop indefinitely.

## 7. Memory Hygiene and Logging

- Use `secrecy`/`zeroize` for key material and decrypted secrets; avoid cloning; minimize lifetime.
- Best-effort memory locking where available; do not claim guaranteed erasure because OS swapping,
  compiler optimizations, or runtime copies may retain data. State this limitation in security docs.
- Redact secrets in errors, tracing fields, panic messages, and API error details. Debug formatting
  for secret types is disabled.
- Core dumps/crash reporting are not automatic; no telemetry.

## 8. Error Codes

`vault_not_initialized`, `vault_locked`, `vault_already_initialized`, `vault_invalid_password`,
`vault_invalid_recovery_key`, `vault_corrupted`, `vault_record_corrupted`, `vault_unsupported_version`,
`vault_kdf_parameters_invalid`, `vault_rotation_in_progress`, `backup_invalid_password`,
`backup_corrupted`, `backup_unsupported_version`, `keychain_unavailable`.

## 9. Testing Requirements

- KDF determinism against fixed vectors; envelope serialization/migration tests.
- AEAD tamper detection on ciphertext, nonce, AAD metadata, and header fields.
- Wrong password, wrong recovery key, corrupted ciphertext, rotated nonce reuse prevention checks.
- Password change preserves record decryption; key rotation re-encrypts all records and crash-resume
  behavior (simulated failures at batch boundaries).
- Backup/restore round-trip including wrong passphrase and truncation.
- Recovery-key flow invalidates old recovery key.
- No plaintext secret appears in database files, logs, or API responses (grep/fixture tests).
- KDF parameter upgrade path unlocks old and re-wraps with new parameters.
