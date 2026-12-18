# Encryption

## 1. Cryptographic Architecture

```text
Master password ──Argon2id(salt, m=64 MiB, t=3, p=1 default, calibrated)──► KEK (32 B)
                                                                  │
                  XChaCha20-Poly1305(key=KEK, nonce=random 24 B)   │ wraps
                                                                  ▼
Recovery key (32 random bytes) ──HKDF-SHA256──► RK ──► Vault Master Key (VMK, 32 B)
                                                                  │
              ┌──────────────────── HKDF-SHA256(VMK, salt=vault_id, info=context) ──────────────┐
              ▼                                   ▼                                           ▼
   "messh/vault/v1/record"            "messh/sync/v1/object"                  "messh/sync/v1/manifest"
        record key 32 B                     object key 32 B                          manifest key 32 B
              │                                   │                                           │
   XChaCha20-Poly1305 per record       XChaCha20-Poly1305 per object           XChaCha20-Poly1305 per manifest
   random 24 B nonce, AAD metadata      random 24 B nonce, AAD ids/revision    random 24 B nonce, AAD
```

## 2. Algorithms and Parameters

| Purpose | Algorithm | Parameters |
| --- | --- | --- |
| Password KDF | Argon2id (`argon2` crate) | Salt 16 random bytes; default m=65536 KiB, t=3, p=1; calibrated at creation/password change where appropriate; max bounds validated on read to prevent DoS |
| Encryption | XChaCha20-Poly1305 (`chacha20poly1305`) | 256-bit key, 192-bit random nonce per message, 128-bit tag |
| Subkey derivation | HKDF-SHA256 (`hkdf` + `sha2`) | Salt = vault_id bytes; distinct `info` string per purpose/version |
| Randomness | OS CSPRNG (`getrandom`) | VMK 32 B, recovery key 32 B, salts 16 B, nonces 24 B, tokens 32 B, IDs UUIDv7 |
| Hashing/integrity | SHA-256 | Fingerprints and sync chunk/object integrity (integrity checks are not a substitute for AEAD authentication) |
| Transport | TLS (rustls preferred) | Provider HTTPS; mandatory TLS for opt-in remote web access |

Do not implement custom cryptographic primitives or protocols. Use mature libraries through safe
high-level APIs.

## 3. Nonces and IVs

- Every encryption operation uses a freshly generated random 192-bit nonce from the OS CSPRNG.
- Nonces are stored alongside ciphertext in the versioned envelope.
- Nonce reuse under the same key is catastrophic for ChaCha20-Poly1305; key/nonce generation paths
  are centralized in `messh-vault` and tested. Sync object encryption uses a per-object random
  nonce with a unique key derivation context; manifests use random nonces.
- Encryption of the same plaintext twice produces different ciphertext.

## 4. AAD and Metadata Binding

Associated data is canonical UTF-8/bytes and must be identical on decrypt:

- **VMK wrap:** `messh-vault-key-v1` + `\n` + vault_id + `\n` + generation.
- **Recovery wrap:** `messh-vault-recovery-v1` + `\n` + vault_id + `\n` + recovery_id.
- **Vault record:** `messh-record-v1\n<vault_id>\n<record_id>\n<record_type>\n<revision>\n<schema_version>`.
- **Sync object envelope:** `messh-sync-object-v1\n<vault_id>\n<object_id>\n<revision>\n<schema_version>`.
- **Sync manifest/head:** `messh-sync-manifest-v1\n<vault_id>\n<device_id>\n<generation>\n<schema_version>`.
- **Chunk references:** include encrypted chunk hash and index in the object envelope metadata
  (authenticated by the object AEAD).

Changing any bound field (moving ciphertext to another record, revision, or type) causes AEAD
authentication failure. Envelope schema versions are included in AAD; migrations must decrypt with
old AAD construction and re-encrypt with new if the construction changes.

## 5. Vault Envelope Security

- `vault.mvh` contains the KDF parameters/salt, wrapped VMK, optional recovery wrap metadata, vault
  id, format version, generation, and timestamps. No plaintext secrets.
- Envelope is written atomically (temp file 0600 + fsync + rename + directory fsync where
  available) to avoid partial writes.
- Unlock validates format/version and KDF parameter bounds before running Argon2id; unsupported
  future major version fails safely without modification.
- Wrong password/recovery key produces an indistinguishable AEAD failure (`vault_invalid_password` /
  `vault_invalid_recovery_key` at the operation level, without internal detail leakage).
- Failed unlock attempts are rate-limited in memory (and optionally persisted as a soft counter) to
  slow local UI brute force; offline brute force resistance relies on Argon2id and password strength.

## 6. Encryption at Rest Scope

Encrypted:

- All vault records (SSH private keys, passphrases, passwords, OAuth tokens, provider secrets).
- Vault envelope wrapping material.
- Sync objects and manifests (always encrypted before leaving the core).
- Backup archives.
- Optional: database page encryption is not implemented separately; sensitive records are
  individually encrypted, and non-sensitive configuration/host metadata remains plaintext SQLite
  content protected by OS filesystem permissions. This is documented to avoid overstating
  protection: a stolen disk exposes hosts/notes/metadata but not credentials when vault is locked.

Not encrypted (by design):

- Non-sensitive host names, group names, tags, UI settings, themes, workspace layouts, audit
  metadata.
- Log files (must contain no secrets; contain operational metadata).
- In-memory decrypted data while vault is unlocked.
- Remote storage object keys/identifiers (random UUID-derived) and sizes/timing metadata.

## 7. Synchronization Encryption Details

- Object payloads are canonical JSON (or defined serialization) with type, id, revision, parent
  revisions, schema version, tombstone flag, fields. Entire payload encrypted.
- Remote keys do not include plaintext names/hostnames; only vault_id/device_id/object_id/revision
  (random UUIDs) and `.enc` suffix.
- Manifest/head files are encrypted; provider metadata (file names, sizes, modified timestamps,
  revision ids) remains visible to the provider. Chunking may reveal approximate object size;
  padding is optional future work (documented limitation).
- Integrity: decrypt+AEAD verifies authenticity; chunk/object SHA-256 hashes verify transfer
  integrity and are checked before writing locally. AEAD failure rejects the object; never fall
  back to unauthenticated content.
- Vault key rotation derives new sync keys; old ciphertext is not automatically re-encrypted remotely
  unless a sync/rotation migration uploads new objects; see sync/rotation docs.

## 8. Transport Security

- Provider API calls use HTTPS/TLS with certificate verification. Plain HTTP WebDAV is rejected
  unless explicit opt-in with warning; OAuth flows use HTTPS and PKCE/state validation.
- SSH transport security is provided by the SSH protocol via `russh` with host key verification;
  messh does not implement SSH cryptography.
- Loopback web UI is local HTTP by default (loopback-only); sensitive browser access is protected by
  tokens/cookies/origin checks. Remote web access requires TLS termination and application auth.
- No custom "encrypted" local IPC layer: local IPC security relies on OS permissions, peer UID, and
  bearer tokens; encryption is not claimed for same-user IPC.

## 9. Crypto Agility and Migration

- Envelopes carry version numbers and algorithm identifiers; decryption dispatches on version.
- New KDF parameters can be adopted on password change/unlock upgrade by deriving the new KEK with
  current parameters and rewrapping the VMK (old parameters remain readable).
- Version/algorithm migrations are explicit, verified, atomic, and preserve a recoverable old state
  on failure.
- Removing an old algorithm requires a migration path and documented security review.

## 10. Key Management Failures and Limits

- Losing the master password, recovery key, and any backup makes decryption impossible. messh has
  no backdoor or key escrow.
- Device removal does not revoke copied keys; rotate server-side credentials and vault keys as
  documented in [credential-management.md](credential-management.md).
- Backup archives are only as strong as the backup passphrase; lost backup passphrases cannot be
  recovered.
- Memory zeroization is best-effort; see [credential-management.md](credential-management.md).

## 11. Verification and Test Vectors

- Unit tests with fixed Argon2id parameters/vectors for KDF derivation, HKDF contexts, and
  wrap/unwrap.
- Tamper tests: flipping bits in nonce/ciphertext/AAD/tag/header fields fails decryption/validation.
- Nonce uniqueness checks in test harnesses (no reuse under same key in deterministic simulations).
- Known-answer interoperability tests for envelope serialization across versions.
- Fuzz/property tests for envelope parsing, base64 decoding, and sync object decryption bounds;
  malformed inputs never panic or allocate unbounded memory.
- Cryptographic dependencies are tracked for advisories in supply-chain monitoring.
