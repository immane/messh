# 0003 — Vault Key Hierarchy, Argon2id, XChaCha20-Poly1305

- **Status:** Accepted

## Context

Credentials (passwords, private keys, passphrases, provider tokens) must be encrypted at rest,
unlocked locally with a master password or recovery key, rotatable without re-encrypting with a
password-derived key directly, and safe for backup/sync. Algorithms and crates must be mature and
audited; no custom cryptography.

## Decision

- Key hierarchy per `docs/specifications/vault-format.md`:
  - Master password → Argon2id (version 0x13) → 32-byte KEK, parameters bounded in the vault
    envelope and validated on load; default parameters targeted for desktop interactivity and
    upgraded on unlock when policy requires.
  - KEK unwraps a random 32-byte Vault Master Key (VMK) stored in `vault.mvh` using
    XChaCha20-Poly1305 with AAD binding vault id + generation.
  - HKDF-SHA256 derives independent subkeys from VMK for record encryption and sync
    object/manifest encryption with documented context strings.
  - Each encrypted record uses a fresh random 24-byte nonce and XChaCha20-Poly1305 with AAD binding
    vault/record metadata/generation; record rows store ciphertext and metadata only.
  - Optional recovery key (256-bit random, HKDF-wrapped VMK with separate AAD) and backup archives
    with independent passphrase-derived keys; backup format versioned and authenticated.
- Password change rewraps the same VMK with a new salt/nonce and increments generation. Key
  rotation generates a new VMK and re-encrypts records in transactional batches using a crash-safe
  journal; the header swap is atomic, and old-generation rows are purged only after verified swap
  (or rolled back on failure).
- Only audited crates from the RustCrypto ecosystem are used for primitives; secrets use
  zeroizing wrappers and are never logged or persisted in plaintext. Test fixtures include
  tamper/AAD/bounds tests and test-only reduced KDF parameters clearly separated from production
  defaults.

## Consequences

- Password changes are cheap (rewrap VMK); key rotation is an O(number of records) operation that
  must be resumable/crash-safe and tested at batch boundaries.
- Sync keys derive from VMK, so rotation requires re-encrypting/re-uploading sync objects/heads and
  handling mixed-generation states per protocol; documented in vault/sync specs.
- Losing both master password and recovery key is unrecoverable by design; backup remains essential.
- Alternative considered: password directly as data-encryption key (rejected: rotation requires
  full rewrite and exposes more usage of password-derived key); AES-GCM (rejected in favor of
  XChaCha20-Poly1305's 192-bit nonce safety for random nonces; ChaCha20-Poly1305 widely audited).
