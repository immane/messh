# Extension API Specification (v1)

## 1. Transport and Framing

- Executable extensions are child processes spawned by the daemon extension host with stdin/stdout
  pipes. stderr is captured as bounded logs.
- Protocol: JSON-RPC 2.0, newline-delimited JSON (one object per line, UTF-8, no embedded raw
  newlines in strings). Max message size 1 MiB default; larger messages are a protocol violation
  and terminate the instance.
- Extension stdout is reserved for protocol; logging goes to stderr.
- No shell is used to spawn; the manifest supplies an executable path/args resolved inside the
  extension install directory.
- Each extension instance is bound to its extension id, install version, and granted permission
  snapshot; protocol version negotiation happens during initialize.

## 2. Manifest (`messh-extension.json`)

```json
{
  "manifest_version": 1,
  "id": "dev.messh.nxa",
  "name": "nxa Assistant",
  "description": "Optional AI assistant integration over scoped messh capabilities.",
  "version": "0.1.0",
  "author": "messh contributors",
  "license": "MIT",
  "api_version": 1,
  "kind": "executable",
  "entrypoint": {
    "command": "bin/nxa-adapter",
    "args": ["--stdio"],
    "working_dir": "."
  },
  "capabilities": [
    { "name": "hosts.list", "reason": "Show hosts available for analysis." },
    { "name": "hosts.inspect", "reason": "Inspect connection metadata for the selected host." },
    { "name": "sessions.list", "reason": "List sessions for context." },
    { "name": "remote.exec", "reason": "Run user-approved diagnostic commands." },
    { "name": "remote.read_file", "reason": "Read files for analysis with approval/scope." },
    { "name": "tasks.create", "reason": "Track long-running diagnostics." },
    { "name": "ui.panel", "reason": "Provide the assistant panel UI." }
  ],
  "contributes": {
    "commands": [
      { "id": "nxa.openPanel", "title": "Open nxa Assistant" }
    ],
    "panels": [
      { "id": "nxa.assistant", "title": "nxa Assistant", "icon": "sparkles" }
    ],
    "status_items": [],
    "themes": [],
    "snippets": [],
    "storage_providers": []
  },
  "settings": {
    "type": "object",
    "properties": {
      "model": { "type": "string", "default": "" },
      "showUntrustedWarning": { "type": "boolean", "default": true }
    }
  },
  "data_policy": {
    "processes_remote_content": true,
    "network_access": "external"
  }
}
```

Rules:

- `id`: reverse-DNS stable immutable identifier; `version`: SemVer.
- `api_version`: required protocol major version (integer); mismatch fails activation.
- `kind`: `"declarative"` has no entrypoint/process and only validated static contributions
  (themes, snippets, workspace presets, keybinding presets).
- `capabilities`: requested capabilities with human-readable reasons; unknown capability names are
  rejected during manifest validation (forward-compatible extension SDK versions may declare only
  known ones).
- `contributes` references declared UI/commands; IDs namespaced by extension id.
- `settings` JSON schema describes non-sensitive settings; sensitive values must not be stored
  there.
- Manifest and package files must not contain path traversal; limits on manifest size (64 KiB),
  file counts/size for packages, and string lengths.

## 3. Initialization Handshake

1. Extension host spawns process and sends a request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "extension/initialize",
  "params": {
    "protocol_version": 1,
    "extension_id": "dev.messh.nxa",
    "extension_version": "0.1.0",
    "granted_capabilities": [
      { "capability": "hosts.list", "scope": {}, "expires_at": null },
      { "capability": "remote.exec", "scope": { "host_ids": ["..."] }, "expires_at": "2026-01-01T01:00:00Z", "approval": "per_action" }
    ],
    "settings": { "model": "" },
    "core_info": { "version": "0.1.0", "platform": "macos-arm64" }
  }
}
```

2. Extension responds with its identity and supported protocol version:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "extension_id": "dev.messh.nxa",
    "version": "0.1.0",
    "protocol_version": 1
  }
}
```

3. Host sends `extension/activated` notification; extension begins work.
4. On mismatch/invalid response, host terminates process and marks extension failed
   (`extension_version_incompatible`/`extension_protocol_error`).
5. Capability grants may change at runtime; host sends `extension/permissions_changed` notification
   with the updated list. The extension must re-read grants; core independently enforces them.
6. Deactivation: host sends request `extension/deactivate`; extension stops accepting work, cancels
   tasks where possible, responds within timeout (default 5 s), then host sends
   `extension/shutdown` and waits, then kills process if needed.

## 4. Capability Calls (Extension → Core)

The extension invokes JSON-RPC requests on the core by method name equal to the capability:

```json
{ "jsonrpc": "2.0", "id": 42, "method": "remote.exec",
  "params": { "host_id": "...", "command": "systemctl status nginx", "timeout_secs": 30 } }
```

Success response:

```json
{ "jsonrpc": "2.0", "id": 42, "result": { "exec_id": "...", "stdout": "...", "stderr": "...", "exit_code": 0, "truncated": false } }
```

Error response:

```json
{ "jsonrpc": "2.0", "id": 42,
  "error": { "code": -32001, "message": "Permission denied",
             "data": { "messh_code": "permission_denied", "capability": "remote.exec", "details": {} } } }
```

Rules:

- Every call is authorized against current grants/scopes/expiry before execution.
- Sensitive calls (`remote.exec`, `remote.write_file`, `sessions.open`, `sessions.write`,
  `sessions.close`) block until user approval when required; the call returns `approval_required`
  only if the API supports async approval continuation (initial implementation may block with
  progress notifications and timeout, returning `approval_denied`/`approval_expired`). The core
  emits `approval.created` events to UI; approval is never granted via extension messages.
- Cancellation: extension sends notification `$/cancelRequest` with `{ "id": 42 }`; host cancels
  in-flight operation where safe and returns `operation_cancelled`. Deactivation/revocation also
  cancels.
- Output size limits: capability results bounded (for example 1 MiB inline; larger results use
  pagination/streaming methods defined below). Errors must not include secrets.

### 4.1 Capability Methods (initial set)

| Method | Params | Result notes |
| --- | --- | --- |
| `hosts.list` | `{}` or `{ query? }` | Host metadata list (no secrets) scoped to granted hosts |
| `hosts.inspect` | `{ host_id }` | Host profile metadata (non-secret) |
| `sessions.list` | `{}` | Session metadata list (authorized/scope) |
| `sessions.open` | `{ host_id, cols?, rows? }` | Opens isolated session via approval; returns session metadata/id (not input access unless granted) |
| `sessions.inspect` | `{ session_id }` | State/dimensions/attachment metadata |
| `sessions.read` | `{ session_id, after_seq? }` | Grants subscription/stream? Initial: returns recent output snapshot limited; streaming uses notifications `session.output` after subscription grant |
| `sessions.subscribe` | `{ session_id }` | Subscribe to `session.*` events for that session within grant scope |
| `sessions.write` | `{ session_id, data_base64 }` | Restricted; requires `sessions.write` grant and approval unless explicitly autonomous; bounded size |
| `sessions.close` | `{ session_id }` | Requires approval/grant |
| `remote.exec` | `{ host_id, command, timeout_secs?, env? }` | Dedicated SSH exec channel; user approval; returns stdout/stderr/exit |
| `remote.stat` | `{ host_id, path }` | SFTP stat |
| `remote.list_files` | `{ host_id, path, cursor?, limit? }` | Paged listing |
| `remote.read_file` | `{ host_id, path, max_bytes? }` | Bounded read (default max 1 MiB); larger via paging params |
| `remote.write_file` | `{ host_id, path, content_base64, mode?, precondition? }` | Requires approval; safe temp+replace semantics; returns conflict error if precondition fails |
| `workspace.inspect` | `{}` | Non-sensitive layout/panel list |
| `workspace.open_panel` | `{ panel_type, panel_id? }` | User-visible action (may require user confirmation depending on settings) |
| `tasks.create` | `{ title, kind? }` | Extension-owned long-running task handle; bounded count |
| `tasks.status` | `{ task_id }` | Status/progress |
| `tasks.cancel` | `{ task_id }` | Cancel extension-owned task |
| `ui.notify` | `{ level, title, message }` | User notification (rate-limited/sanitized) |

Future capability names require manifest/API updates; unknown methods receive
`permission_denied`/method-not-found error.

### 4.2 Streaming and Subscriptions

- Terminal output for sessions is not sent wholesale in JSON over the extension channel by default.
  If `sessions.read`/`sessions.subscribe` is granted, the host sends bounded JSON notifications:

```json
{ "jsonrpc": "2.0", "method": "session.event",
  "params": { "session_id": "...", "event": "state_changed", "state": "Connected", "ts": "..." } }
```

- Output snapshots are bounded and rate-limited; extensions needing continuous output must use an
  explicitly granted session read subscription with credit/flow control executed by the host
  (extension host drops/terminates slow consumers). Binary/large data is base64 in JSON with size
  caps initially.

## 5. UI Contribution Protocol (Declarative Panels)

Initial extension panel UI is a constrained declarative component protocol; no arbitrary HTML or
JavaScript inside extension panels. The trusted frontend renders components and routes events.

Extension → Core notifications (from extension to host) use `ui.panel.update`:

```json
{ "jsonrpc": "2.0", "method": "ui.panel.update",
  "params": {
    "panel_id": "nxa.assistant",
    "view": {
      "type": "column",
      "children": [
        { "type": "text", "text": "Select a host to inspect." },
        { "type": "button", "id": "run-diagnostics", "label": "Run diagnostics", "action": "run_diagnostics" },
        { "type": "code", "language": "text", "text": "untrusted output shown as data" },
        { "type": "progress", "value": 0.5, "label": "Analyzing" }
      ]
    }
  }
}
```

Component whitelist (v1): `column`, `row`, `text`, `code`, `notice`, `input`, `button`, `table`,
`progress`, `tabs` (basic). Limits: tree depth ≤ 16, node count ≤ 2,000, string lengths bounded,
no URLs auto-loaded, no raw HTML/markdown/script. Actions from user interactions are delivered to
the extension as request/notification:

```json
{ "jsonrpc": "2.0", "method": "ui.action", "params": { "panel_id": "nxa.assistant", "action": "run_diagnostics", "payload": {} } }
```

The core validates `panel_id` belongs to the extension and that UI capabilities are granted.
Panel views disappear/freeze when the extension is inactive; workspace layouts treat missing
extension panels gracefully.

## 6. Core → Extension Notifications

| Method | Meaning |
| --- | --- |
| `extension/activated` | Handshake complete; extension may begin |
| `extension/permissions_changed` | Updated grant list; extension must honor and core enforces |
| `extension/deactivate` (request) | Graceful stop requested |
| `extension/shutdown` (request) | Exit now after cleanup |
| `session.event` | Subscribed session state/ownership/etc. (no secrets) |
| `approval.state` | Optional notification of pending/resolved approvals for context |
| `task.cancel` | Cancel a task requested by core/user |
| `host.key_conflict` / security notices where granted | Non-secret notices relevant to granted scope |

Extensions must ignore unknown notifications/methods they do not implement (respond
method-not-found for unknown requests).

## 7. Permission Scopes and Approval Representation

Grant entries delivered during initialize and updates:

```json
{
  "capability": "remote.exec",
  "scope": { "host_ids": ["uuid-a"], "session_ids": [], "path_prefixes": [] },
  "expires_at": "2026-01-01T01:00:00Z",
  "autonomous": false,
  "approval": "per_action"
}
```

- `scope` fields absent/empty mean all within the capability's allowed domain (still requires
  grant); `host_ids`/`session_ids` restrict explicitly.
- `autonomous: false` + `approval: "per_action"` means each sensitive call prompts the user.
- Autonomous grants (`autonomous: true`) require explicit user creation with expiry and scope and
  are shown prominently in UI.
- The extension cannot modify grants; attempting to call settings/permission methods fails.

## 8. Error Codes (JSON-RPC `data.messh_code`)

`permission_denied`, `permission_scope_denied`, `permission_expired`, `approval_required`,
`approval_denied`, `approval_expired`, `extension_not_found`, `extension_disabled`,
`extension_failed`, `extension_protocol_error`, `extension_version_incompatible`, `manifest_invalid`,
`request_cancelled`, `resource_limit_exceeded`, `not_found`, `validation_failed`, `conflict`,
`provider_unavailable` (for future provider extensions), `internal_error`.

Standard JSON-RPC codes used for parse/invalid request/method not found/internal error; messh code
always provided in `data.messh_code` for domain errors.

## 9. Versioning and Compatibility

- `api_version` is a major integer. Additive methods/fields/capability names within v1 are allowed
  when older extensions remain compatible; extensions must ignore unknown result fields/events.
- Breaking changes require `api_version` increment and updated SDK docs; old extensions are not
  activated with incompatible protocol.
- Capability names and method semantics are stable within v1; new capabilities require user grants
  even if an extension update adds them.
- SDK (`packages/extension-sdk`) documents types, manifest schema, JSON-RPC helpers, and testing
  utilities.

## 10. Security and Limits Summary

- All calls authorized by core; default deny; scoped/expiring grants; immediate revocation.
- Sensitive actions require approval unless explicitly autonomous; approvals are UI-originated.
- No secrets/keys/tokens in any extension message; errors sanitized.
- Message size 1 MiB, depth limits, in-flight request limit (32), timeouts, rate limits, bounded
  logs, task limits, UI tree/size limits.
- Process isolation limits documented: same OS user initially; no OS sandbox claim until
  implemented and tested.
- Extension cannot auto-install/activate from synchronized metadata; permissions are device-local.

## 11. Test Scenarios

- Handshake success/mismatch/malformed; permission snapshot and updates.
- Every capability: denied without grant, scope violation, expiry, approval approved/denied,
  cancellation, result containment.
- Protocol fuzzing: invalid JSON lines, oversized line, deep nesting, unknown methods, duplicate
  ids, responses to non-existent requests.
- Crash during call, hung extension, stderr flood, stdout non-JSON data → isolated failure.
- UI tree validation rejects unsupported components/oversized/dangerous strings; actions scoped.
- Secret scan of extension channel messages confirms no raw keys/passwords/tokens.
