# Application API Specification (v1)

## 1. Overview

The daemon exposes a versioned HTTP/1.1 + WebSocket API consumed by CLI, TUI, web, and desktop
frontends. Extensions use the separate JSON-RPC protocol in [extension-api.md](extension-api.md).
The API is versioned under `/api/v1`.

- JSON bodies: UTF-8 `application/json`.
- Binary streams: WebSocket binary frames or HTTP streaming endpoints as specified.
- Times: RFC 3339 UTC strings with millisecond precision where practical.
- IDs: UUIDv7 strings.
- Authentication and transport rules: see [../architecture/ipc.md](../architecture/ipc.md) and
  [../security/web-security.md](../security/web-security.md).

## 2. Authentication and Common Headers

| Header | Requirement |
| --- | --- |
| `Authorization: Bearer <token>` | Required for local IPC clients (daemon token) |
| `Cookie: messh_session=<opaque>` | Browser/desktop loopback session (HttpOnly, SameSite=Strict) |
| `X-Messh-Requested-With: messh` | Required on state-changing browser/loopback requests |
| `Origin` | Validated on browser/loopback state-changing requests and WebSocket upgrades |
| `Host` | Must be an allowed loopback/configured host (DNS rebinding defense) |
| `X-Request-Id` | Optional client id echoed in responses/errors for correlation |
| `If-Match` | Optional revision precondition for PATCH/DELETE (equivalent to `expected_revision` body field) |

Unauthenticated endpoints: `GET /api/v1/health` (minimal status only; no sensitive info) and
`POST /api/v1/auth/bootstrap` (requires single-use bootstrap token in body).

Requests requiring vault secrets fail with `vault_locked` (HTTP 423) when locked.

## 3. Response Envelopes and Errors

Success responses return the resource object or `{}`/`204 No Content` for operations with no body.
List endpoints return:

```json
{ "items": [ /* ... */ ], "next_cursor": "optional-opaque-cursor" }
```

Errors use a single envelope with stable codes:

```json
{
  "error": {
    "code": "host_key_mismatch",
    "message": "The server presented a different host key.",
    "details": { "host": "example.com", "port": 22, "old_fingerprint": "SHA256:...", "new_fingerprint": "SHA256:..." },
    "request_id": "optional",
    "retryable": false
  }
}
```

HTTP status mapping: `400` invalid request, `401` unauthenticated, `403` forbidden,
`404` not found, `405` method not allowed, `409` conflict/revision conflict, `413` payload too
large, `422` validation/domain error, `423` vault locked, `429` rate limited, `500` internal error,
`502`/`503` provider/daemon unavailable. Domain error codes are authoritative; clients must not
parse `message` strings.

### Error Codes (non-exhaustive, stable)

Common: `invalid_request`, `validation_failed`, `unauthorized`, `forbidden`, `not_found`,
`method_not_allowed`, `conflict`, `revision_conflict`, `payload_too_large`, `rate_limited`,
`unsupported_api_version`, `operation_cancelled`, `not_implemented`, `internal_error`.

Auth: `auth_bootstrap_invalid`, `auth_session_expired`, `auth_origin_rejected`,
`auth_csrf_rejected`, `auth_host_rejected`.

Vault: `vault_not_initialized`, `vault_already_initialized`, `vault_locked`,
`vault_invalid_password`, `vault_invalid_recovery_key`, `vault_corrupted`,
`vault_record_corrupted`, `vault_unsupported_version`, `vault_kdf_parameters_invalid`,
`vault_rotation_in_progress`, `backup_invalid_password`, `backup_corrupted`,
`backup_unsupported_version`, `keychain_unavailable`.

SSH/host: `host_key_unknown`, `host_key_rejected`, `host_key_mismatch`, `host_key_conflict`,
`ssh_network_error`, `ssh_timeout`, `ssh_auth_failed`, `ssh_agent_unavailable`,
`ssh_unsupported_algorithm`, `ssh_protocol_error`, `ssh_channel_closed`,
`ssh_backend_unavailable`, `key_passphrase_invalid`, `identity_unsupported`.

Sessions: `session_not_found`, `session_limit_reached`, `session_attachment_limit_reached`,
`not_input_owner`, `invalid_dimensions`, `attachment_not_found`, `session_not_connected`.

SFTP/transfers: `sftp_error`, `path_invalid`, `file_not_found`, `permission_denied_remote`,
`file_conflict`, `transfer_not_found`, `transfer_failed`, `transfer_cancelled`,
`payload_too_large_remote`, `symlink_loop`.

Sync: `provider_not_found`, `provider_disabled`, `provider_auth_failed`, `provider_rate_limited`,
`provider_unavailable`, `provider_capability_unsupported`, `sync_vault_locked`,
`sync_conflict_not_found`, `sync_rollback_detected`, `sync_remote_object_missing`,
`sync_corrupted_object`, `sync_in_progress`, `sync_not_configured`.

Extensions/approvals: `extension_not_found`, `extension_disabled`, `extension_failed`,
`extension_protocol_error`, `extension_version_incompatible`, `manifest_invalid`,
`permission_denied`, `permission_scope_denied`, `permission_expired`, `approval_not_found`,
`approval_expired`, `approval_denied`, `approval_required`, `resource_limit_exceeded`,
`task_not_found`.

Daemon: `daemon_unavailable`, `daemon_shutting_down`, `daemon_protocol_mismatch`.

## 4. Concurrency and Idempotency

- Syncable resource reads include `revision`. PATCH requests may include `expected_revision` or
  `If-Match`; mismatch returns `409 revision_conflict` with current resource.
- DELETE on syncable resources creates a tombstone and returns `204`; repeated DELETE returns
  `404` unless `Idempotency-Key` is provided (optional support for client retries).
- Create requests that require retry safety should not be retried blindly; clients reconcile via
  list endpoints after reconnection.

## 5. System and Auth Endpoints

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/health` | Unauthenticated minimal health `{ "status": "ok" }` |
| GET | `/api/v1/info` | Daemon version, API version(s), platform, capabilities, vault state summary |
| GET | `/api/v1/daemon/status` | Uptime, session count, daemon mode, lock state (non-sensitive) |
| POST | `/api/v1/daemon/shutdown` | Graceful shutdown (authorized; confirmation body `{ "confirm": true }`) |
| POST | `/api/v1/auth/bootstrap` | Body `{ "token": "..." }` → sets session cookie, returns session info |
| GET | `/api/v1/auth/session` | Current session metadata (expiry, auth kind) |
| POST | `/api/v1/auth/logout` | Destroys session and clears cookie |

## 6. Settings and Import/Export

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/settings` | Effective non-secret settings and config path |
| PATCH | `/api/v1/settings` | Update settings (partial object; secrets rejected) |
| POST | `/api/v1/imports/openssh` | Body `{ "content": "<ssh_config text>", "apply": false }` (bounded ≤1 MiB) → preview or apply summary of hosts/identities; never reads arbitrary server paths |
| POST | `/api/v1/imports/keys` | Body `{ "content": "<key text>", "passphrase": "...?" , "name": "..." }` → identity metadata (secret stored in vault) |
| GET | `/api/v1/export/non-sensitive` | Non-sensitive JSON export (no secrets; documented format) |

Server-side arbitrary local path reads/writes are not exposed via the HTTP API. CLI/embedded
commands may read user files directly with OS permissions.

## 7. Hosts, Groups, Tags

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/hosts` | List hosts; query `q`, `group_id`, `tag_id`, `favorite`, `limit`, `cursor` |
| POST | `/api/v1/hosts` | Create host (validated; returns resource with revision) |
| GET | `/api/v1/hosts/{id}` | Get host |
| PATCH | `/api/v1/hosts/{id}` | Update host (expected_revision supported) |
| DELETE | `/api/v1/hosts/{id}` | Tombstone/delete host (confirmation for destructive effects) |
| POST | `/api/v1/hosts/{id}/duplicate` | Duplicate host (new id; identity reference reused) |
| GET/POST | `/api/v1/host-groups` | List/create host groups |
| GET/PATCH/DELETE | `/api/v1/host-groups/{id}` | Get/update/delete group (children detached, not cascade deleted) |
| GET/POST | `/api/v1/tags` | List/create tags |
| PATCH/DELETE | `/api/v1/tags/{id}` | Update/delete tag |
| PUT/DELETE | `/api/v1/hosts/{id}/tags/{tag_id}` | Assign/remove tag |

Host resource fields: `id`, `name`, `hostname`, `port`, `username`, `host_group_id`, `identity_id`,
`favorite`, `icon`, `color`, `notes`, `connection_profile` (non-secret JSON), `tags` (ids),
`created_at`, `updated_at`, `revision`.

## 8. Identities

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/identities` | List identities (metadata only) |
| POST | `/api/v1/identities` | Create identity metadata + secret input (secret encrypted into vault; response metadata only) |
| GET | `/api/v1/identities/{id}` | Get identity metadata (no secret) |
| PATCH | `/api/v1/identities/{id}` | Update metadata or replace secret (requires unlock) |
| DELETE | `/api/v1/identities/{id}` | Delete identity (confirmation if referenced; hosts keep/clear refs per rules) |
| POST | `/api/v1/identities/{id}/export` | **Restricted**: explicitly confirmed export of exportable software key; returns key material once; audited; hardware/agent/non-exportable fails |
| PUT | `/api/v1/identities/{id}/passphrase` | Change stored key passphrase (requires unlock, old passphrase) |

Identity metadata fields: `id`, `name`, `kind`, `public_key`, `algorithm`, `fingerprint_sha256`,
`comment`, `has_secret`, `has_passphrase`, `key_source` (external path/hint), `created_at`,
`updated_at`, `revision`. Responses never include private key/password/passphrase values.

## 9. Known Hosts and Interactive Prompts

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/known-hosts` | List known-host entries (`hostname`, `port`, `key_type`, `fingerprint_sha256`, `status`, `source`, timestamps) |
| POST | `/api/v1/known-hosts` | Explicitly trust a host key (requires fingerprint/key input and confirmation; audited) |
| PATCH | `/api/v1/known-hosts/{id}` | Revoke/replace trust with explicit confirmation |
| DELETE | `/api/v1/known-hosts/{id}` | Remove entry (audited) |
| GET | `/api/v1/prompts` | List pending interactive prompts (host key decisions, keyboard-interactive, approvals may be separate) |
| POST | `/api/v1/prompts/{id}/respond` | Respond to prompt: `{ "decision": "accept"|"reject"|"cancel"|"replace_host_key", "responses": ["..."] }` (secret responses allowed in body over authenticated local transport, never logged) |
| POST | `/api/v1/prompts/{id}/cancel` | Cancel prompt |

Prompts have TTL and are bound to the session/connection attempt that created them; responding to
an expired/completed prompt returns `not_found`/`conflict`.

## 10. Sessions and Terminal Streams

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/sessions` | List session metadata (state, host snapshot, dimensions, attachments, input owner, timestamps) |
| POST | `/api/v1/sessions` | Create/connect shell session: `{ "host_id": "...", "identity_id": "...?", "cols": 120, "rows": 32, "terminal_type": "xterm-256color", "attach": false }` → 202 session resource; state events follow |
| GET | `/api/v1/sessions/{id}` | Session metadata and buffer range (`first_seq`, `last_seq`) |
| POST | `/api/v1/sessions/{id}/terminate` | Terminate session explicitly |
| POST | `/api/v1/sessions/{id}/attach` | Create attachment `{ "after_seq": 0?, "observer": false? }` → `{ attachment_id, input_owner, cols, rows, first_seq, last_seq }` |
| POST | `/api/v1/sessions/{id}/detach` | Detach `{ "attachment_id": "..." }` |
| POST | `/api/v1/sessions/{id}/input-owner` | `{ "action": "claim"|"release"|"takeover", "attachment_id": "..." }` |
| POST | `/api/v1/sessions/{id}/resize` | Resize from input owner `{ "attachment_id": "...", "cols": 120, "rows": 32 }` (equivalent WS frame; validates owner) |
| WS | `/api/v1/sessions/{id}/terminal?attachment_id=...&after_seq=...` | Terminal binary stream; see [terminal-stream.md](terminal-stream.md) |

Session resource fields: `id`, `state`, `kind` (`shell`|`exec`), `host_id`, `host_name`, `hostname`,
`port`, `username`, `cols`, `rows`, `terminal_type`, `created_at`, `state_changed_at`,
`input_owner_attachment_id`, `attachments` (ids/meta), `first_seq`, `last_seq`, `error` (code/message,
no secrets).

### Non-Interactive Exec

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/v1/exec` | `{ "host_id": "...", "command": "uptime", "identity_id": "..."? , "timeout_secs": 30? }` → `{ "exec_id": "..." }` (202) |
| GET | `/api/v1/exec/{id}` | Status and bounded result (`exit_code`, signal, truncated stdout/stderr if small, duration) |
| WS | `/api/v1/exec/{id}/stream` | Binary stream: stdout (kind `0x10`), stderr (`0x11`), exit/status (`0x12`), auth same as API; bounded queues |
| DELETE | `/api/v1/exec/{id}` | Cancel exec operation |

Exec output is untrusted data. The caller must be authorized for the host; extension callers use
the extension capability path (with approvals), not the owner API.

## 11. SFTP and Transfers

SFTP sessions are opened against an active SSH session:

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/v1/sftp/sessions` | `{ "session_id": "..." }` → `{ "sftp_id": "..." }` |
| DELETE | `/api/v1/sftp/sessions/{sftp_id}` | Close SFTP session |
| GET | `/api/v1/sftp/sessions/{sftp_id}/list?path=/&cursor=&limit=` | Directory listing (paged; entries include name, path, type, size, mtime, permissions, symlink target) |
| GET | `/api/v1/sftp/sessions/{sftp_id}/stat?path=` | Stat/lstat metadata |
| POST | `/api/v1/sftp/sessions/{sftp_id}/mkdir` | `{ "path": "..." }` |
| POST | `/api/v1/sftp/sessions/{sftp_id}/rename` | `{ "from": "...", "to": "..." }` |
| POST | `/api/v1/sftp/sessions/{sftp_id}/chmod` | `{ "path": "...", "mode": "0644" }` |
| DELETE | `/api/v1/sftp/sessions/{sftp_id}/file` | `{ "path": "...", "confirm": true }` (destructive confirmation; audited) |

Transfers stream bytes without exposing server-side local filesystem paths:

| Method | Path | Description |
| --- | --- | --- |
| POST | `/api/v1/transfers` | Create transfer `{ "direction": "upload"|"download", "sftp_id": "...", "remote_path": "...", "precondition": { "mtime_ms": ..., "size": ..., "sha256": "..." }? }` → 201 transfer resource with `content_url` (streaming endpoint path) |
| GET | `/api/v1/transfers` | List transfers (queued/running/done/failed/cancelled) |
| GET | `/api/v1/transfers/{id}` | Transfer status/progress/error |
| PUT | `/api/v1/transfers/{id}/content` | Upload streamed bytes (`Content-Type: application/octet-stream`); server writes temp remote file and replaces atomically after precondition verification |
| GET | `/api/v1/transfers/{id}/content` | Download streamed bytes (chunked) |
| POST | `/api/v1/transfers/{id}/cancel` | Cancel transfer (cleanup temp files best-effort) |

For remote editing, clients download content with metadata, edit locally, and upload with
`precondition` (mtime/size/sha256) so concurrent external modifications return `file_conflict`
rather than silently overwriting. Uploads use temporary remote file + rename where the server
supports it; otherwise documented fallback behavior.

## 12. Vault

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/vault/status` | `{ state: "uninitialized"|"locked"|"unlocked"|"corrupted", vault_id?, generation?, keychain_enabled?, auto_lock_minutes }` |
| POST | `/api/v1/vault/init` | `{ "password": "...", "enable_keychain": false }` → `{ "recovery_key": "...", "vault_id": "..." }` (recovery key returned once; response never logged) |
| POST | `/api/v1/vault/unlock` | `{ "password": "..." }` or `{ "use_keychain": true }` → status |
| POST | `/api/v1/vault/lock` | Lock vault |
| POST | `/api/v1/vault/change-password` | `{ "current_password": "...", "new_password": "..." }` |
| POST | `/api/v1/vault/recover` | `{ "recovery_key": "...", "new_password": "..." }` → `{ "recovery_key": "<new>" }` |
| POST | `/api/v1/vault/recovery/regenerate` | Requires unlocked + password re-auth; returns new recovery key once |
| POST | `/api/v1/vault/rotate-key` | `{ "password": "...", "confirm": true }` → starts rotation (long-running; progress events); requires unlocked |
| POST | `/api/v1/vault/backup` | `{ "passphrase": "..." }` → streams encrypted backup archive (`application/octet-stream`) |
| POST | `/api/v1/vault/restore` | Upload encrypted backup stream/body plus `passphrase`, `confirm` (multipart or two-step metadata+content) |

All vault endpoints operate over authenticated local transport; password fields are excluded from
logging/error details.

## 13. Synchronization

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/sync/status` | Providers summary, last run, pending changes, conflicts, checkpoints state |
| GET/POST | `/api/v1/sync/providers` | List/create provider config (non-secret; credential input stored in vault) |
| GET/PATCH/DELETE | `/api/v1/sync/providers/{id}` | Manage provider |
| POST | `/api/v1/sync/providers/{id}/authenticate` | Start/complete auth: start returns device flow instructions or OAuth URL/state; complete accepts code/token; secrets stored in vault |
| POST | `/api/v1/sync/providers/{id}/health` | Health check (auth validity, list permission, rate limit state) |
| POST | `/api/v1/sync/providers/{id}/run` | Run sync (`{ "mode": "pull"|"push"|"both" }`, default both); returns run id; events report progress |
| POST | `/api/v1/sync/run` | Run default/all enabled providers |
| GET | `/api/v1/sync/conflicts` | List conflicts |
| POST | `/api/v1/sync/conflicts/{id}/resolve` | `{ "resolution": "local"|"remote"|"keep_both"|"merge", "details": {...} }` (revision guarded) |

Provider config examples (non-secret): `{ "kind": "local_folder", "name": "Home", "config": { "path": "/mnt/sync/messh" } }`,
`{ "kind": "github_gist", "name": "My Gist", "config": { "gist_id": "..." } }`,
`{ "kind": "google_drive", "name": "Drive", "config": { "folder": "appDataFolder" } }`,
`{ "kind": "webdav", "name": "Nextcloud", "config": { "base_url": "https://...", "username": "..." } }`.

## 14. Snippets, Workspaces, Themes

| Method | Path | Description |
| --- | --- | --- |
| GET/POST | `/api/v1/snippets` | List/create snippets |
| GET/PATCH/DELETE | `/api/v1/snippets/{id}` | Manage snippet |
| POST | `/api/v1/snippets/{id}/render` | Render parameter placeholders `{ "params": { "name": "value" } }` → resolved text (no execution) |
| GET/POST | `/api/v1/workspaces` | List/create workspaces (validated layout JSON) |
| GET/PATCH/DELETE | `/api/v1/workspaces/{id}` | Manage workspace |
| POST | `/api/v1/workspaces/{id}/activate` | Set active workspace |
| GET/POST | `/api/v1/themes` | List/create themes (validated, no JS) |
| GET/PATCH/DELETE | `/api/v1/themes/{id}` | Manage theme (built-ins protected; duplicate allowed) |

Snippets are never executed by these endpoints. Execution happens by sending rendered text (or
explicit exec) through authorized session/exec APIs, with UI confirmation for destructive snippets.

## 15. Extensions, Permissions, Approvals, Tasks

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/extensions` | List installed extensions and status |
| POST | `/api/v1/extensions/install` | Install from uploaded manifest/package content (bounded); validates schema; executable extensions remain inactive |
| GET | `/api/v1/extensions/{id}` | Extension details (manifest, status, permissions) |
| POST | `/api/v1/extensions/{id}/enable` | Enable (requires API/UI user action; does not grant capabilities) |
| POST | `/api/v1/extensions/{id}/disable` | Disable and deactivate |
| DELETE | `/api/v1/extensions/{id}` | Uninstall with confirmation |
| GET | `/api/v1/extensions/{id}/permissions` | List grants |
| POST | `/api/v1/extensions/{id}/permissions` | Grant `{ capability, scope, expires_at?, autonomous? }` with explicit confirmation; audited |
| DELETE | `/api/v1/extensions/{id}/permissions/{grant_id}` | Revoke immediately |
| GET | `/api/v1/approvals` | Pending approvals (extension/nxa sensitive actions) |
| POST | `/api/v1/approvals/{id}/decide` | `{ "decision": "approve"|"deny" }` |
| GET | `/api/v1/tasks` | Extension/background task list |
| POST | `/api/v1/tasks/{id}/cancel` | Cancel task |

## 16. Audit and Events

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/audit?limit=&cursor=&action=&since=` | Bounded audit log query (no secrets in entries) |
| WS | `/api/v1/events` | Event subscription WebSocket; see [event-protocol.md](event-protocol.md) |

## 17. Versioning and Compatibility

- `/api/v1` is stable within a major version: additive fields/endpoints are allowed; clients ignore
  unknown fields/events. Removing/renaming fields or changing semantics requires `/api/v2`.
- Clients check `GET /api/v1/info` protocol version before use; mismatch yields a clear error and no
  destructive fallback.
- Event names and error codes are stable within v1; new codes/events may be added.
- Deprecation policy: announce in docs/changelog, keep supported for at least one minor release
  series where practical.
