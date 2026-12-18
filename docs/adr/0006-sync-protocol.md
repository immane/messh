# 0006 — Bring-Your-Own-Storage Encrypted Sync Protocol

- **Status:** Accepted

## Context

Synchronization must work without a messh-operated server, treat providers as untrusted, support
offline/multi-device edits, conflicts, interrupted operations, corrupted remote data, rollback
detection, and providers with weak consistency (no reliable compare-and-swap, small files, rate
limits). Requirements exclude syncing the SQLite file and complex CRDTs unless justified.

## Decision

- Define a versioned encrypted sync format (`docs/specifications/sync-protocol.md`):
  - Client-side encryption under keys derived from the VMK (HKDF contexts `messh/sync/v1/object`
    and `messh/sync/v1/manifest`); XChaCha20-Poly1305 with 24-byte random nonces and AAD binding
    vault/object/device/revision/schema metadata.
  - Remote layout `messh/v1/<vault_id>/` with immutable object revisions, chunk files for large
    payloads, per-device immutable manifests, and a per-device head pointing at the current
    manifest generation. Only the owning device writes its own head; no cross-device CAS is
    required.
  - Entities serialize as object payloads with `revision`, `parent_revisions`, `device_id`,
    `schema_version`, timestamps, and `deleted` tombstones. Embedded secrets (identity private
    keys) reuse vault record ciphertext instead of plaintext.
  - Sync run: health check → pull remote heads/manifests/objects (verify sizes/hashes/AEAD) →
    three-way merge using revision ancestry → push new revision objects, then manifest, then head,
    updating checkpoints only after acknowledgements.
  - Conflicts create explicit conflict records and preserve recoverable copies; SSH key/credential
    and known-host conflicts are never auto-resolved. Provider rollback detection compares remote
    generation/digest against a trusted checkpoint; limitation for newly enrolled devices is
    documented.
  - GC/tombstone retention, device enrollment packages (expiry/single use), provider migration,
    and category exclusions are specified; no database-file sync and no CRDT.

## Consequences

- Works with weak providers (Gist, folder, Drive, WebDAV) at the cost of more files/requests and
  eventual GC; manifests/objects accumulate until GC.
- Merge logic/conflict handling must be extensively tested with fault injection; remote content is
  untrusted (bounded parsing, no plaintext metadata in keys).
- Device removal cannot revoke already copied keys; documentation/UI must recommend credential
  rotation.
- Alternative considered: syncing SQLite (rejected: conflicts/providers/mutable file corruption);
  server-coordinated sync (rejected: no official server, user-owned storage requirement); CRDT
  merge (rejected as unnecessary complexity for credential/config data; conservative conflict
  preservation is required).
