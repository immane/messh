# Synchronization Architecture

## 1. Goals and Boundaries

- Synchronize encrypted configuration and exportable secrets through storage the user controls.
- Treat every storage provider as untrusted; providers see only ciphertext and opaque object keys.
- Never synchronize the SQLite database file as one mutable object.
- Preserve conflicts and never silently overwrite the only valid copy of a key or credential.
- Work without compare-and-swap support by using immutable objects and per-device heads.
- Keep the engine independent of specific providers via a versioned `StorageProvider` interface.

Architecture separation is mandatory: local persistence (`messh-store`), vault cryptography
(`messh-vault`), serialization/object model, sync engine/conflict resolution (`messh-sync`),
provider implementations/authentication, and UI (frontends) are distinct layers.

## 2. Synchronizable Data

Configurable categories (default enabled):

- Hosts, host groups, tags, favorites, host notes, connection profiles (non-secret parts).
- Identities (metadata and exportable encrypted key material).
- Public keys and known hosts (treated as security-sensitive).
- Password credentials stored in vault.
- Snippets (never auto-executed).
- Port forwarding profiles.
- Application/terminal themes, keyboard shortcuts, workspace layouts.
- Non-sensitive extension settings.

Excluded by default (not synchronized):

- Terminal history, session recordings, temporary files, local caches.
- Device-specific secrets, provider OAuth tokens/refresh tokens.
- Hardware-backed and non-exportable keys (references remain local and may become unresolved on
  other devices with clear UI messaging).
- Extension permissions granted to a particular device.
- Audit logs.

Host trust decisions are security-sensitive: conflicting known-host fingerprints are never
automatically accepted; they surface as conflicts requiring explicit user resolution.

## 3. Remote Layout

Provider keys are opaque strings. The sync layer defines a logical layout that each provider maps
to its capabilities:

```text
messh/v1/<vault_id>/
  devices/<device_id>/head.enc          # mutable only by that device (per-device head)
  manifests/<device_id>/<generation>.enc # optional immutable head history
  objects/<object_id>/<revision>.enc    # immutable encrypted object revisions
  snapshots/<device_id>/<generation>.enc # optional compacted snapshots for GC/rotation
  meta.json                             # optional non-sensitive format marker (version only)
```

- `objects/...` files are immutable and content-addressed by object id + revision id. Writes are
  safe to retry and duplicate writes of identical bytes are idempotent.
- Each device writes only its own `devices/<device_id>/head.enc`; no cross-device mutation and no
  read-modify-write of a shared manifest. Providers without CAS therefore cannot lose concurrent
  head updates.
- Head files are encrypted manifests. They contain the device's known object revisions/tombstones
  summary, checkpoint data, and references to immutable manifests/snapshots. Because providers may
  retain revision history or truncate large files, heads are kept small and point to immutable
  manifests; providers with revision history can retain older heads.
- Object bytes are encrypted envelopes containing a canonical serialized record (type, id,
  revision, parent revisions, schema version, payload, tombstone flag, created metadata). No
  plaintext names or hostnames appear in provider keys.
- `object_id`: stable UUID of the local entity (`host:<uuid>`, `identity:<uuid>`, `known_host:<uuid>`,
  `setting:<key>`, etc.), represented in keys as hex/base64url to avoid path issues.
- `revision`: unique revision id generated per change (UUIDv7-based, opaque). A revision records its
  parent revision(s) to enable three-way merge and conflict detection.
- Chunking: providers with per-file size limits (for example Gist) use chunks expressed as multiple
  immutable object files or chunk parts referenced by the object envelope. Chunk references include
  SHA-256 of encrypted bytes for integrity verification. The provider interface reports size limits
  via capabilities.

## 4. Device Identity and Enrollment

- Each installation/device has a stable `device_id` (UUIDv7) and display name stored locally,
  synchronized via encrypted device records (name only; never OS secrets).
- Enrollment transfers the Vault Master Key to a new device through an explicit user action:
  - **Backup/enrollment file:** device A creates an encrypted enrollment package (or the user
    restores a vault backup) and device B sets its own master password, receiving the VMK wrapped
    to a new local KEK. One-time code/passphrase protects the transfer and expires.
  - **Provider enrollment:** device B must first hold the VMK (from backup/enrollment package);
    only then can it decrypt remote objects pulled from a configured provider.
- Creating a new independent vault on device B and merely pointing it at the same provider does not
  grant access; the UI explains this.
- Device list is stored encrypted; device removal removes the device record from the sync set and
  tells the user that the device may still hold copied keys. **Device removal is not credential
  revocation**; rotate affected credentials on servers if a device is compromised. Vault key
  rotation invalidates future sync decryption on removed devices but cannot erase already copied
  SSH keys.

## 5. Sync Engine Operations

### Status

Report configured providers, last success time, pending local changes, remote head summary, trusted
checkpoint status, conflict count, rate-limit/backoff state.

### Pull

1. Ensure vault unlocked; load provider config and credentials (vault secret reference).
2. List device heads and immutable manifests under the vault prefix.
3. Download new heads/manifests not seen before; verify envelope structure and decrypt with manifest
   key; validate vault id and schema version.
4. For referenced object revisions not present locally, download chunks, verify hashes, decrypt, and
   validate AAD/object metadata.
5. Update remote knowledge state; compute merge plan against local objects.
6. Apply merges transactionally per object; unresolved conflicts become conflict records/copies.
7. Update trusted checkpoint after successful reconciliation (see rollback detection).
8. Emit sync events; never delete remote data during pull.

### Push

1. Collect local changes since last successful push (dirty objects/tombstones/conflicts resolution).
2. Create new immutable encrypted object revisions and upload with retry; verify upload by reading
   metadata/etag or hash where supported.
3. Write encrypted per-device head atomically where provider supports, otherwise write full head
   with provider-appropriate replacement (local folder temp+rename; Gist PATCH; Drive update).
4. Update local pushed-state and checkpoint only after provider acknowledges head write.
5. Partial failure: objects uploaded remain valid and reusable; head not advanced until all
   referenced objects exist; next run resumes.

### Run

Pull then push (or configured order), with provider health check, exponential backoff on network
errors/rate limits, and cancellation. Concurrent runs per provider are serialized locally.

## 6. Merge and Conflict Resolution

Each object carries `revision` and `parent_revisions` (typically one parent; merges may have two).

Cases:

| Local | Remote | Base | Result |
| --- | --- | --- | --- |
| unchanged | changed | known | fast-forward local |
| changed | unchanged | known | push local later |
| both changed, different fields mergeable | same base | known | three-way field merge for safe metadata (hosts/tags/groups/settings), new merged revision with two parents |
| both changed, credential/key or non-mergeable | same base | known | create conflict record; preserve both copies (for example conflict copy entity with clear name suffix); never discard |
| created independently | — | none | both retained (IDs differ) |
| changed | deleted | known | conflict: preserve changed object as conflict copy and tombstone; user resolves |
| deleted | deleted | known | keep tombstone |
| both created same id (unlikely) | — | none | conflict preserving both revisions |

Rules:

- Automatic merge only for safe fields with explicit field rules (for example host display name,
  group assignment, tags, favorite/color/notes). Credentials, private keys, passwords, host keys,
  auth profiles, and known-host trust records are never auto-merged.
- A conflict copy has a new object id and revision, references the conflict record, and remains a
  normal usable entity so the user can pick either.
- Resolution creates a new revision whose parents include the resolved revisions; conflict record
  marked resolved; audit entry written.
- Tombstones record deletion time, device, and revision. Tombstone retention default 90 days;
  garbage collection only after retention and compaction, never removing revisions referenced by
  live/current known heads.
- Deterministic merge behavior is covered by fixtures; property tests check idempotence and no-loss
  invariants.

## 7. Rollback Detection and Checkpoints

- Each device stores a local trusted checkpoint containing the last seen head digest/revision for
  each device id and the remote snapshot digest.
- On pull, if a remote head regresses to an older generation or digest that contradicts the
  checkpoint, sync fails with `sync_rollback_detected` and requires explicit user confirmation to
  re-trust (for example after restoring a provider account).
- Providers with revision history may allow advisory checks; providers without it cannot prove
  freshness.
- **Limitation:** a newly enrolled device has no trusted checkpoint and cannot detect rollback
  before its first trusted sync. Document this in UI and
  [../roadmap/known-limitations.md](../roadmap/known-limitations.md).
- Checkpoints are local and never synchronized (a compromised provider must not be able to reset
  them).

## 8. Provider Capabilities and Concurrency

The `StorageProvider` interface (see
[../specifications/sync-provider-api.md](../specifications/sync-provider-api.md)) exposes
capabilities: `conditional_write`, `atomic_replace`, `revision_history`, `immutable_objects`,
`batch_operations`, `remote_locking`, plus size/key limits.

- The engine relies on immutable object files and per-device head ownership so it does not require
  CAS for normal convergence.
- Where `atomic_replace` is absent, a head update can be interrupted leaving a partial file. Head
  files include a complete envelope with an integrity hash; readers ignore/decrypt-fail invalid
  partial heads and can linger until retry overwrites. Objects referenced by a head are uploaded
  before the head; an interrupted head write can at worst leave unreferenced objects (safe, GC'd
  later).
- No claim of atomic multi-writer transactions is made for Gist or any provider that cannot
  provide it. The per-device-head design provides convergence without loss for ordinary concurrent
  device edits.

## 9. Providers

- **Local Folder (G8):** user-selected directory; atomic replace via temp file + rename; supports
  conditional writes best-effort using file metadata/hash; no remote trust (still encrypts data
  because the folder may be synced by another tool).
- **GitHub Gist (G8):** OAuth device flow (public client id, no client secret) or fine-grained PAT
  with `gist` scope; token stored in vault. Secret Gist is treated as potentially public; only
  ciphertext is uploaded. Uses Gist file API; handles rate limits (429/403 with reset headers),
  network retry/backoff, truncation/size limits with chunking, and no CAS assumption. Existing Gist
  selection and creation supported; revision tracking via file metadata where available.
- **Google Drive (G9):** OAuth 2.0 native application flow with PKCE and loopback redirect;
  `drive.appdata` scope where feasible; no confidential client secret embedded in binaries; user
  documentation explains OAuth consent/verification requirements. Uses app data folder files and
  metadata; handles rate limits and partial uploads.
- **WebDAV (G9):** HTTPS with Basic auth or provider-specific app passwords (vault-stored); uses
  PROPFIND/GET/PUT/DELETE/MKCOL; ETag `If-Match`/`If-None-Match` conditional writes where supported,
  capability-detected. Reject plaintext HTTP unless explicitly configured with warning.
- Reserved: S3-compatible, Dropbox, OneDrive, Git repositories, self-hosted services. Adding a
  provider implements the trait and contract tests.

## 10. Security Requirements

- Encrypt before upload at the object and manifest layer; provider keys reveal only vault id,
  device ids, opaque entity/revision ids (UUID-derived). Consider whether vault id/device ids leak
  metadata: they are random identifiers, not user data.
- AEAD AAD binds vault id, object id, revision, schema version, and envelope type; tampered or
  swapped objects fail decryption.
- Verify object hashes/chunk hashes and reject mismatches; never write unverified plaintext to local
  storage. Corrupted remote objects are skipped and reported; local data preserved.
- Provider authentication uses least-privilege scopes; tokens stored in vault and excluded from
  sync; token refresh failures surface actionable errors without logging tokens.
- No plaintext credentials in Gist or other remote storage under any circumstances; secret Gists
  are not considered private.
- Provider-supplied metadata (names, errors) is untrusted input and sanitized before UI display/log.
- Sync operations require unlocked vault (keys derived from VMK); lock cancels/fails in-flight sync
  per policy, leaving state consistent.

## 11. Failure and Recovery Behavior

- Network failure: retry with capped exponential backoff, preserve local dirty state, resume next
  run; no partial local transaction.
- Rate limit: honor retry-after/reset, report status, no tight loop.
- Interrupted upload: immutable objects can be re-uploaded or detected by metadata; head never
  written before its objects.
- Interrupted download: partial temp data discarded; resumes by listing missing objects.
- Corrupted remote data: reported per object; other objects continue; conflict/repair guidance.
- Provider migration: export/re-upload encrypted objects to a new provider; local state retains
  revisions; no plaintext conversion.
- Remote deleted objects: detect missing referenced objects as `sync_remote_object_missing` and
  treat as conflict/repair, never as deletion of local objects.

## 12. Testing Requirements

- Fake in-memory provider with injectable failures (rate limits, partial writes, missing objects,
  no-CAS mode, revision history mode) and contract tests run against each real provider adapter
  with fixture servers/mocks.
- Two- and three-device convergence tests with offline edits, concurrent edits, deletions, conflict
  resolution, interruption at each step, corrupted ciphertext, rollback detection, checkpoint
  behavior for new devices, tombstone GC, provider migration.
- Verify remote storage contains no plaintext hostnames, usernames, credentials, or key material in
  fixtures/test scans.
