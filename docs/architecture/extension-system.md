# Extension System

## 1. Goals

- Extend messh without modifying the core.
- Prefer out-of-process extensions over an unrestricted native plugin ABI.
- Default deny permissions enforced by the trusted core, not the frontend.
- Isolate crashes and bound resource usage.
- Provide stable versioned contracts for commands, panels, status items, storage providers,
  automation tools, monitoring, and AI integrations (such as nxa).

## 2. Extension Kinds

1. **Declarative extensions:** static data only, no executable code. Examples: themes, snippet
   packs, keybinding presets, workspace presets. Declared by manifest and validated against schema.
2. **Executable extensions:** separate processes communicating over authenticated local IPC
   (JSON-RPC 2.0 over stdio initially). They are untrusted by default and require explicit user
   enablement and capability grants.

No native dynamic library plugin ABI is introduced in the initial product. An extension cannot
load code into the messh daemon process.

## 3. Process and Transport Model

- The daemon's extension host spawns executable extensions as child processes using the manifest's
  entrypoint (no shell interpolation; absolute executable or manifest-relative path resolved inside
  the installed extension directory).
- Transport: newline-delimited JSON (one JSON-RPC message per line) over stdin/stdout. stderr is
  captured into capped logs (never secrets). Messages have a maximum size (default 1 MiB) and a
  maximum nesting depth; oversized/malformed messages cause a protocol error and termination of the
  instance.
- Extension stdout is reserved for protocol frames; extensions must log to stderr.
- The host authenticates the child by construction (spawned by daemon) and uses per-instance
  random connection identifiers; single-instance per extension install unless manifest allows
  multiple.
- Initial protocol methods: `extension/initialize` handshake, `extension/activated`,
  `extension/deactivate`, `extension/shutdown`, capability requests, UI panel/command messages.
  Full schema in [../specifications/extension-api.md](../specifications/extension-api.md).
- Resource limits: process memory/CPU limits are best-effort per platform; host enforces message
  size, request timeout, in-flight request count, rate limits, and output buffer caps. Extensions
  run as the same OS user initially; process isolation does not prevent filesystem/network access
  available to the user account. Platform sandboxing (for example seatbelt/AppContainer/namespace)
  is a future enhancement and must be documented as a limit, not claimed as present.

## 4. Extension Manifest

Manifest file `messh-extension.json` in the extension directory, validated against a versioned
schema:

- `id`: reverse-DNS stable identifier (for example `dev.messh.nxa`), immutable across versions.
- `name`, `description`, `version` (SemVer), `author`, `license`, `homepage` (non-normative UI).
- `api_version`: protocol version integer/range required.
- `kind`: `declarative` or `executable`.
- `entrypoint`: for executable: `command` + `args` + optional `working_dir` relative to install
  dir; no shell.
- `capabilities`: requested capabilities with reason strings.
- `contributes`: commands, panels, status bar items, themes, snippets, storage providers (reserved),
  settings schema.
- `settings`: typed JSON schema for extension settings, marked non-sensitive; sensitive values must
  use vault-backed capability APIs, not settings.
- `data_policy`: declares whether extension processes remote content or connects to network.

Installation validates ID/version/schema, rejects path traversal in file references, verifies
optional package signatures if present, and never auto-installs executable extensions from synced
metadata. Sync may carry declarative presets only when enabled and safe; executable extensions and
their device-local permission grants are not synchronized.

## 5. Capability Permission Model

Conceptual levels (guide UX, not a replacement for granular capabilities):

- L0 Observe explicitly authorized output.
- L1 Structured inspection.
- L2 Approved command execution.
- L3 Approved modifications.
- L4 Explicitly scoped autonomous operation.

Implemented capabilities are granular strings with scopes and constraints. Initial capability set:

| Capability | Description | Default scope constraint |
| --- | --- | --- |
| `hosts.list` | List host metadata (no secrets) | All or selected hosts |
| `hosts.inspect` | Read host profile metadata for a host | Host-scoped |
| `sessions.list` | List session metadata | All or selected sessions |
| `sessions.open` | Request opening a new session | Host-scoped + user approval |
| `sessions.inspect` | Read session metadata/dimensions/state | Session-scoped |
| `sessions.read` | Observe terminal output stream | Session-scoped, explicit, time-limited |
| `sessions.subscribe` | Subscribe to session events | Session-scoped |
| `sessions.write` | Write input to a session | Highly restricted; not granted to AI by default |
| `sessions.close` | Terminate a session | Session-scoped + approval |
| `remote.exec` | Execute commands over dedicated SSH exec channel | Command approval + host scope |
| `remote.stat`, `remote.list_files`, `remote.read_file` | Structured remote inspection | Host/path scope |
| `remote.write_file` | Modify remote files | File approval + path scope |
| `workspace.inspect` | Read layout metadata | Workspace-scoped |
| `workspace.open_panel` | Open/activate a panel | User-visible action |
| `tasks.create`, `tasks.status`, `tasks.cancel` | Long-running extension tasks | Own tasks |
| `ui.notify`, `ui.panel`, `ui.status_item`, `ui.commands` | Contributed UI surfaces | Own contributions |

Rules:

- Deny by default. Grants are per extension, optionally per host/session, with expiration and
  revocation.
- Grants require explicit user action in the UI/CLI; permission prompts display the requesting
  extension, capability, scope, and reason.
- The core enforces authorization for every request. Frontend hiding is not enforcement.
- Read-only semantics are enforced through restricted operations (for example `remote.read_file`
  uses SFTP read), never by string-matching shell commands as "read-only".
- Sensitive operations (command execution, file modification, session open/write/close) require
  per-action approval unless the user explicitly granted a scoped autonomous grant (for example
  time-limited L4) with clear display.
- Revocation immediately denies new requests and cancels in-flight requests where safe; the
  extension is notified and may continue only with remaining capabilities.
- Extension permission changes and high-impact actions append audit records (extension id,
  capability, scope, decision, redacted details).

## 6. Lifecycle

```text
Installed (inactive) → Validated → Enabled → Starting → Handshake → Active
Active → Deactivating → Inactive
Any → Failed (crash/protocol error) → restarted only if user-configured or explicit action
Any → Removed (uninstall; permissions and data removed with confirmation)
```

- Executable extensions are inactive after installation until explicitly enabled.
- Handshake negotiates `api_version`, extension identity, and exactly the granted capabilities.
  Mismatch fails activation with a clear error.
- Crashes are isolated: daemon marks the extension failed, drops pending requests with errors, emits
  an event/notification, and does not crash. Automatic restart is off by default (or bounded retry
  with backoff if enabled).
- Deactivation requests graceful shutdown with bounded timeout, then terminates the process.
- Extension-provided panels disappear or show unavailable state when the extension is inactive;
  workspace layouts handle missing panel types gracefully (see
  [../specifications/workspace-format.md](../specifications/workspace-format.md)).
- Extension settings live in local store keyed by extension id; sensitive values must be stored
  through vault capability APIs, not settings.

## 7. Contributions

- **Commands:** registered IDs with optional keybinding suggestions; invoked by user or permitted
  callers; results/errors shown in UI.
- **Panels:** extension declares panel type metadata; actual content is rendered by the frontend
  either as sandboxed declarative UI descriptions or via a dedicated extension WebView/iframe/panel
  surface with restricted messaging. Runs of extension UI must not gain Tauri/daemon privileges
  beyond granted capabilities. Initial implementation supports constrained panel UI protocols
  rather than arbitrary privileged DOM access.
- **Status bar items:** text/icon/state updates with size limits and rate limits.
- **Themes/snippets/workspaces:** validated static definitions; snippets never auto-execute.
- **Storage providers (reserved):** future extension capability exposes providers through the core
  sync provider interface; must follow the same encryption boundary (provider sees ciphertext only).

## 8. Extension Isolation Limits

- Process isolation prevents memory corruption from affecting the daemon and supports kill/restart,
  but the child still runs under the same OS user and can access files/network unless platform
  sandboxing is enabled.
- Document clearly: do not install untrusted executable extensions. Signatures/package manifests
  improve provenance but do not replace capability enforcement.
- Secrets are never passed to extensions; capability calls broker operations in the core.
- UI extension surfaces are constrained so they cannot issue arbitrary API calls beyond granted
  capabilities and the user's own session.

## 9. Developer SDK

- `packages/extension-sdk` provides TypeScript/Rust-appropriate typed message structs, JSON-RPC
  helpers, manifest validation docs, and a mock extension for tests.
- A reference extension `extensions/nxa` exercises the contract.
- The SDK is versioned with the protocol; examples and tests are maintained in the repository.
- API changes follow a compatibility policy: additive changes within a major version; breaking
  changes require a new `api_version` and documented migration.

## 10. Error Model and Limits

Stable extension error codes: `extension_not_found`, `extension_disabled`, `extension_failed`,
`extension_protocol_error`, `extension_version_incompatible`, `manifest_invalid`,
`permission_denied`, `permission_scope_denied`, `permission_expired`, `approval_required`,
`approval_denied`, `request_cancelled`, `resource_limit_exceeded`, `extension_crashed`.

Limits (defaults configurable within bounds):

- Max message size 1 MiB; max in-flight requests 32; request timeout 30 s unless operation-specific;
  event rate limit; max concurrent extensions 16; max log lines retained per extension (bounded).
- Extensions cannot create unbounded background work; host limits active tasks and kills on
  deactivation.

## 11. Security Testing Requirements

- Default deny for every capability; scope enforcement for host/session/path/time limits.
- Malformed JSON, unknown methods, oversized frames, protocol version mismatch, slow/hung
  extension, crash during request, cancellation, revocation mid-flight.
- Attempts to access vault/tokens through every API surface fail; raw key material never returned.
- Approval bypass attempts via remote content or forged messages are rejected.
- Extension cannot forge events/audit records as core actors.
