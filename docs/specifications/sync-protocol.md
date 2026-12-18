# Synchronization Protocol Specification (v1)

## 1. Principles

- Providers are untrusted byte stores addressed by opaque string keys.
- All object/manifest payloads are encrypted client-side with keys derived from the Vault Master
  Key (VMK); providers see only ciphertext and random identifiers.
- No compare-and-swap requirement: each device writes only its own immutable objects and its own
  head; heads point to immutable manifests.
- Changes are represented as immutable object revisions with parent revision references; merge and
  conflict handling happen locally after downloading verified objects.
- No synchronization of the SQLite file.

## 2. Key Derivation

- `object_key = HKDF-SHA256(VMK, salt = vault_id_bytes, info = "messh/sync/v1/object")`
- `manifest_key = HKDF-SHA256(VMK, salt = vault_id_bytes, info = "messh/sync/v1/manifest")`
- Every encryption uses a fresh random 24-byte nonce and XChaCha20-Poly1305.
- AAD strings below are canonical UTF-8 and bind vault/object/device/revision/schema metadata.

## 3. Remote Layout

```text
messh/v1/<vault_id>/
  meta.json                                  # {"format":"messh-sync-root","version":1} (non-sensitive; optional)
  devices/<device_id>/head.enc               # mutable only by <device_id>; small encrypted head
  manifests/<device_id>/<generation>.enc     # immutable encrypted manifest snapshot
  objects/<object_id>/<revision>.enc         # immutable encrypted object envelope (small inline)
  objects/<object_id>/<revision>.p<NNN>      # immutable encrypted ciphertext chunk (when chunked)
  snapshots/<device_id>/<generation>.enc     # optional compacted state for GC (reserved)
```

- `<object_id>` is URL/path-safe encoded `type:uuid` (for example `host-<uuid>` using lowercase
  hex/UUID with a single separator; exact encoding documented in implementation and stable across
  versions). It contains no user names/hostnames.
- `<revision>` is an opaque UUIDv7-based revision id generated per change.
- `<device_id>` is a UUIDv7 generated at device enrollment.
- `<generation>` is a monotonically increasing u64 per device (starting at 1) for manifests and
  heads; head plaintext contains the current generation and manifest reference.

## 4. Object Format

### 4.1 Object Envelope (file `objects/<object_id>/<revision>.enc`)

UTF-8 JSON:

```json
{
  "format": "messh-sync-object",
  "version": 1,
  "vault_id": "<uuid>",
  "object_id": "host:<uuid>",
  "revision": "<revision>",
  "schema_version": 1,
  "nonce": "base64(24)",
  "ciphertext": "base64(...)",         // when payload is inline (small objects)
  "chunked": false,
  "chunks": []                          // when chunked: [{"key":"objects/.../rev.p000","sha256":"hex","size":123}, ...]
}
```

- Ciphertext is XChaCha20-Poly1305 over UTF-8 serialized object payload.
- AAD: `"messh-sync-object-v1\n" + vault_id + "\n" + object_id + "\n" + revision + "\n" + schema_version`.
- If the encrypted bytes exceed `chunk_size_bytes` (default 512 KiB, capped by provider limits),
  ciphertext is split into immutable chunk files at documented keys; `chunks` lists `key`, `size`,
  and `sha256` of each chunk in order; `ciphertext` is null and `chunked` is true. Download
  concatenates chunks in order, verifies each chunk hash and total length, then AEAD-opens.
- Envelope size is bounded (small inline objects capped, for example ≤768 KiB; larger objects must
  be chunked).
- Writes are idempotent: identical bytes may be re-uploaded; differing bytes under the same
  revision key are rejected locally (revision ids are unique per change) and treated as remote
  corruption if encountered.

### 4.2 Object Payload (plaintext before encryption)

```json
{
  "format": "messh-sync-object-payload",
  "version": 1,
  "vault_id": "<uuid>",
  "object_id": "host:<uuid>",
  "entity_type": "host",
  "entity_id": "<uuid>",
  "revision": "<revision>",
  "parent_revisions": ["<previous revision>"],
  "schema_version": 1,
  "deleted": false,
  "created_at": "RFC3339",
  "updated_at": "RFC3339",
  "device_id": "<uuid>",
  "data": { /* entity fields, canonical JSON */ },
  "conflict": null
}
```

Entity types and `data`:

- `host`: host fields (name, hostname, port, username, group reference by id, tags ids, favorite,
  icon, color, notes, connection_profile non-secret) — no secrets.
- `host_group`, `tag`: metadata.
- `identity`: metadata plus embedded encrypted secret record object if applicable:
  ```json
  "secret_record": {
    "id": "<uuid>", "record_type": "identity_private_key", "schema_version": 1,
    "revision": "<record revision>", "nonce": "base64(24)", "ciphertext": "base64(...)",
    "key_generation": 1
  }
  ```
  The embedded ciphertext is the vault record ciphertext; decryption happens only locally with the
  vault key, preserving record AAD (vault id, record id/type/revision/schema version). This avoids
  placing plaintext secrets inside sync object plaintext.
- `known_host`: hostname, port, key_type, public_key, fingerprint, status, source, timestamps.
  Conflicts are never auto-accepted.
- `snippet`, `port_forward_profile`, `theme`, `workspace`, `setting`: respective non-secret/defined
  fields. Workspaces/themes carry format versions.
- Device-local items (OAuth tokens, extension permission grants, hardware/agent secrets) are not
  represented as sync objects.

Deletion tombstones are objects with `deleted: true` and empty/minimal `data` (id/type retained),
with a revision and parent references.

## 5. Head and Manifest Format

### 5.1 Head (`devices/<device_id>/head.enc`), written only by that device

Envelope:

```json
{
  "format": "messh-sync-head",
  "version": 1,
  "vault_id": "<uuid>",
  "device_id": "<uuid>",
  "generation": 12,
  "nonce": "base64(24)",
  "ciphertext": "base64(...)"
}
```

Plaintext head:

```json
{
  "format": "messh-sync-head-payload",
  "version": 1,
  "vault_id": "<uuid>",
  "device_id": "<uuid>",
  "generation": 12,
  "vault_key_generation": 1,
  "manifest_key": "manifests/<device_id>/12.enc",
  "manifest_sha256": "hex",
  "created_at": "RFC3339"
}
```

- AAD: `"messh-sync-manifest-v1\n" + vault_id + "\n" + device_id + "\n" + generation + "\n" + schema_version` (schema_version 1).
- Head is small (bounded, for example ≤4 KiB) and contains only the pointer to the immutable
  manifest. Provider head writes can be interrupted without corrupting previously referenced
  manifests; readers reject unparsable/partial heads and rely on previous valid generations or
  retry.

### 5.2 Manifest (`manifests/<device_id>/<generation>.enc`), immutable

Envelope has `format: "messh-sync-manifest"` with the same shared AAD construction
`messh-sync-manifest-v1`; plaintext:

```json
{
  "format": "messh-sync-manifest-payload",
  "version": 1,
  "vault_id": "<uuid>",
  "device_id": "<uuid>",
  "generation": 12,
  "previous_generation": 11,
  "vault_key_generation": 1,
  "created_at": "RFC3339",
  "schema_version": 1,
  "objects": {
    "host:<uuid>": "<revision>",
    "identity:<uuid>": "<revision>",
    "known_host:<uuid>": "<revision>"
  },
  "tombstone_count": 0,
  "last_synced_at": "RFC3339"
}
```

- Manifest lists the object revisions this device considers known/referenced at that generation
  (including deletion tombstones). It is a snapshot index, not a change log; object payloads
  contain parent revision chains for merge history.
- Manifests are encrypted with the manifest key; AAD
  `"messh-sync-manifest-v1\n<vault_id>\n<device_id>\n<generation>\n<schema_version>"`.
- For large vaults, manifests may be chunked using the same chunk mechanism as objects (documented
  by `chunked/chunks` fields and size limits). Manifest chunking is allowed with the same hash
  verification rules.

### 5.3 Head Write Protocol

1. Upload all referenced new objects (and chunks) first; verify success (read-back metadata or
   upload response).
2. Write new immutable manifest `<generation>.enc`.
3. Write `head.enc` pointing to the new generation (provider-appropriate replace; local folder
   temp+rename; Gist PATCH; Drive update).
4. Only after head write acknowledged, update local state `pushed_generation`/checkpoint.

If interrupted after step 1 or 2, unreferenced objects/manifests remain (safe, GC-eligible).
Interrupted head write leaves either old valid head or a corrupt partial file; readers treat
invalid head as missing/error and must not delete remote data.

## 6. Pull, Merge, and Push Algorithm

### 6.1 Pull

1. Require vault unlocked; derive sync keys.
2. List all `devices/*/head.enc`; for each device, fetch and decrypt head (validate vault id,
   format/AAD). If a head is corrupt, record warning; fall back to listing newer
   `manifests/<device_id>/` generations if provider listing supports it; otherwise skip that
   device's updates with an error report (never crash entire sync).
3. Compare generations per device with local `sync_state` trusted checkpoint:
   - Same/lower generation than checkpoint → verify digest; lower/different digest for same
     generation → `sync_rollback_detected` (unless device's own local state indicates reset with
     user confirmation).
   - Higher generation → fetch manifest by key, verify sha256, decrypt/validate.
4. Build the union of object_id → set of revisions visible from all manifests plus local current
   revisions. Download missing `objects/...` envelopes/chunks (bounded concurrent downloads),
   verify hashes, decrypt payloads, validate vault id/object id/revision/AAD.
5. For each object, perform merge decision (§7) using local current revision, downloaded remote
   revisions, and known parent relations. Apply resulting local changes transactionally per object.
   Unresolvable conflicts create conflict records/copies; never discard data.
6. Update `sync_state` per device head digest/generation and local trusted checkpoint after a
   successful reconciliation. Never modify remote state during pull.
7. Emit progress/finish events.

### 6.2 Push

1. Collect local dirty objects (`sync_objects.dirty = 1`, including tombstones and conflict copies).
2. For each new/changed local object, build payload with parent_revisions = base revision(s) used
   and revision = new local revision; encrypt, split if needed, upload immutable object/chunks.
3. Build new manifest generation = local last generation + 1 containing the complete local known
   object index (including tombstones), referencing `vault_key_generation`; encrypt and upload.
4. Update head with new generation and manifest pointer using provider replace semantics.
5. Update local sync bookkeeping/checkpoint after acknowledgment; clear dirty flags for uploaded
   revisions.
6. On partial failure, retry remaining steps in the next run; never advance head to reference
   missing objects.

### 6.3 Full Run

Health check → pull → merge → push (configurable order; default pull then push). Runs per provider
are serialized; offline/rate-limited providers back off and leave local state unchanged.

## 7. Merge and Conflict Rules

Revision graph: each payload lists `parent_revisions` (one parent per normal edit; two for merge
results). For an object:

- If local revision == remote revision → no-op.
- If local is an ancestor of remote (remote chain includes local revision) → fast-forward local to
  remote.
- If remote is an ancestor of local → keep local (will push).
- If both changed from a common base (both parent chains converge to base) or histories diverge:
  - Determine base payload from local history cache or fetched base object if available.
  - For `entity_type` in `host`, `host_group`, `tag`, `snippet`, `port_forward_profile`, `theme`,
    `workspace`, `setting`: apply field-level three-way merge only for explicitly safe fields
    (documented per type). Unsafe fields (connection profile auth settings, host trust fields)
    conflict individually.
  - For `identity` (including embedded secret record), `known_host`, or any secret-bearing/trust
    object: **no automatic merge**; create a conflict record and conflict copy entity with a new
    object id/revision and a clear display suffix (for example `<name> (conflict from <device>)`).
    Both versions are stored/preserved; user resolves later.
  - Deletion conflicts: if one side deleted and the other changed, preserve the changed version as
    a conflict copy and keep the tombstone pending user choice; if both deleted, keep tombstone.
- Independent creates have different UUIDs and simply coexist.
- Merge result revision has `parent_revisions = [local_rev, remote_rev]`, `device_id`/timestamp of
  merging device; conflict copy creation and conflict records are local until resolved/pushed.
- Conflict resolution creates a new revision with parent_revisions including resolved revisions
  and marks `sync_conflicts.state = 'resolved'`.

No automatic merge may lose a secret record or accept a changed host key.

## 8. Trusted Checkpoints and Rollback Detection

Local `sync_state` per provider stores:

```json
{
  "checkpoint_version": 1,
  "vault_id": "...",
  "vault_key_generation": 1,
  "device_heads": {
    "<device_id>": { "generation": 12, "manifest_sha256": "hex", "seen_at": "..." }
  }
}
```

- On pull, if a remote device head generation decreases, or the manifest digest for the same
  generation differs, or a previously seen manifest/key disappears unexpectedly, raise
  `sync_rollback_detected` and pause applying that device's data until the user explicitly
  re-trusts/resets the checkpoint (audited).
- Providers with revision history may offer additional evidence; the checkpoint is authoritative
  locally.
- **Limitation:** a newly enrolled device starts with no checkpoint; it cannot detect rollback
  before its first trusted sync. Documented in UI and known limitations.
- Checkpoints are local only and never uploaded.

## 9. Tombstones and Garbage Collection

- Deletions create tombstone objects with `deleted: true`; manifests retain them for at least
  `tombstone_retention_days` (default 90).
- GC eligibility requires: tombstone age > retention; no current known device manifest references
  that object id with a live revision; and a compaction/snapshot strategy is in place. Object
  revisions superseded by newer current revisions may be pruned after retention when no device
  manifest references them and local history cache no longer needs them.
- GC is conservative and opt-in/manual or scheduled with dry-run counts. Never GC while an
  unreconciled conflict references the revision. Remote deletions are limited to keys this vault
  created (provider key namespace); failures are retried/reported.
- History depth may be bounded (keep N recent revisions/ancestors, for example 20) with old
  history pruned only after retention and when merge/conflict no longer requires it; document
  reduced conflict-merge fidelity if history was pruned.

## 10. Device Enrollment and Removal

- Enrollment requires transferring VMK to the new device via an encrypted enrollment package or
  restored backup:
  - Enrollment package JSON: `{ "format": "messh-enrollment", "version": 1, "vault_id": "...",
    "vault_key_generation": 1, "wrapped_vmk": { "algorithm": "xchacha20poly1305", "nonce": "...",
    "ciphertext": "..." }, "expires_at": "..." }` where wrap key = HKDF(one_time_code_entropy,
    salt=vault_id, info="messh-vault-enrollment-v1"), AAD includes vault_id + expiry. One-time code
    is high entropy (for example 128-bit) displayed to user, single-use, short expiry (for example
    10 minutes). New device generates its own local `vault.mvh` with its own master password
    wrapping the received VMK (or imports vault backup), assigns a new device_id, and registers the
    device record through sync.
  - The existing device adds the new device id to its known devices and warns that enrollment
    exposes all exportable secrets to the new device.
- Device removal deletes/updates the device record via a new sync revision; it does **not** revoke
  copied keys and does not remove remote objects. To revoke access to future sync data, rotate the
  vault key (`vault_key_generation` increments), upload new objects, and re-enroll trusted devices;
  old remote ciphertext under old keys must be deleted by the user/GC. Document remote server
  credential rotation for compromised devices.

## 11. Provider Limitations and Error Handling

- Providers without `atomic_replace`: head writes may be partial; readers validate encryption/AAD
  and reject invalid heads; next successful push repairs. Manifests/objects remain immutable and
  safe.
- Providers without `revision_history`: operations rely on listing and per-device head writes;
  rollback detection uses local checkpoints only.
- Per-file size limits: chunking handles objects/manifests; provider capabilities supply limits.
- Rate limits: retry with exponential backoff honoring retry-after; surface progress/status.
- Missing objects referenced by a manifest: `sync_remote_object_missing`; treat as conflict/repair,
  do not delete local entities; report affected objects.
- Corrupted objects: AEAD/hash failure → `sync_corrupted_object`; skip and report; local data
  preserved; user can re-upload a fresh revision.
- Provider migration: configure a new provider and push local encrypted state; optionally upload
  full object set/manifest; verify before retiring old provider.

## 12. Test Fixtures

- Two/three simulated devices with an in-memory provider supporting fault injection: no-CAS, partial
  writes, size limits/chunking, rate limits, corruption, missing objects, revision history on/off.
- Scenarios: offline concurrent edits, edit/delete, delete/delete, credential conflict, known-host
  conflict, interruption after object upload/before head write, corrupted head/manifest/object,
  rollback detection (existing vs new device), GC retention, provider migration, device enrollment
  package expiry/reuse, old-format version rejection.
- Remote storage scans verify no plaintext hostnames/usernames/passwords/keys in provider content
  and keys.
