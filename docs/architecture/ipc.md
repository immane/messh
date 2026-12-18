# Local IPC and Application API Transport

## 1. Goals

Provide one versioned application API for CLI, TUI, web, desktop, and extensions while:

- Never exposing a public TCP listener by default.
- Authenticating every client request and enforcing authorization in the core.
- Avoiding expensive JSON encoding for terminal byte streams.
- Supporting streaming, backpressure, cancellation, and event subscriptions.
- Keeping transport details out of core business logic.

The wire-level API is specified in [../specifications/api.md](../specifications/api.md) and
[../specifications/terminal-stream.md](../specifications/terminal-stream.md).

## 2. Transports

| Client | Transport | Default endpoint |
| --- | --- | --- |
| CLI | HTTP/1.1 over Unix domain socket / Windows named pipe | `<runtime>/daemon.sock` / `\\.\pipe\messh-daemon-v1` |
| TUI | Same local socket/pipe | Same |
| Desktop (Tauri shell) | Loopback HTTP/WS (or local socket proxy in Rust) | `127.0.0.1:<ephemeral>` with per-launch token |
| Web browser (`messh web`) | Loopback HTTP/WS | `127.0.0.1:<port>` (default ephemeral or configured loopback port) |
| Extension | JSON-RPC 2.0 over stdio | Spawned child process, see [extension-system.md](extension-system.md) |

- The local IPC endpoint is the primary transport for native clients. It uses HTTP/1.1 framing and
  WebSocket upgrade for streams/events (HTTP over UDS/named pipe).
- The loopback TCP listener exists only when `messh web` or the desktop shell requests it. It binds
  loopback addresses only (`127.0.0.1` and/or `::1`).
- No public/remote bind is allowed unless explicit configuration enables remote access, requires
  TLS (typically terminated by a reverse proxy), and enforces application authentication. Tailscale
  or another private network is not a substitute for application authorization.

## 3. Unix Domain Socket Setup

- Directory: `<runtime>/` with mode 0700 (created if missing). Socket `daemon.sock` mode 0600.
- If `XDG_RUNTIME_DIR` is unavailable, use a per-user directory under the OS temp directory
  (`/tmp/messh-<uid>`) with 0700 permissions and verify ownership before use; avoid symlink attacks
  by using `O_NOFOLLOW`/directory checks where available.
- Stale socket detection: connect attempt; if refused and lock file is not held, remove stale socket
  safely.
- Peer credential check: on Unix, verify the connecting process UID equals the daemon UID using
  `SO_PEERCRED` (Linux) / `LOCAL_PEERCRED` (macOS) / `getpeereid` where available as defense in
  depth. Filesystem permissions remain the primary boundary.

## 4. Windows Named Pipe Setup

- Pipe name: `\\.\pipe\messh-daemon-v1` (or user-scoped suffix if needed). Created with a security
  descriptor allowing only the current user SID.
- Single instance enforced by pipe name + lock file; duplicate daemon exits with a clear message.
- HTTP/1.1 and WebSocket upgrade work over the duplex pipe stream.

## 5. Authentication

### 5.1 Local IPC Token

- Daemon generates a random 256-bit token at startup and writes it to `<runtime>/daemon.token` with
  0600 permissions (or uses a stable per-install secret in the data dir with 0600; rotation on
  daemon restart is acceptable and prevents stale access).
- Every HTTP request and WebSocket upgrade over local IPC includes
  `Authorization: Bearer <token>`.
- Token comparison is constant-time; tokens are never logged. CLI/TUI read the token file as the
  same OS user.

### 5.2 Loopback Web Bootstrap

1. `messh web` (or desktop launch) generates a random 256-bit single-use bootstrap token and opens
   the browser to `http://127.0.0.1:<port>/#bootstrap=<token>` (fragment, not sent in HTTP requests
   or referrers).
2. The frontend reads the fragment, immediately clears it from the URL/history, and calls
   `POST /api/v1/auth/bootstrap` with the token.
3. Server verifies token (single use, short TTL default 60 s, bound to loopback origin), creates an
   opaque server-side session with idle/absolute expiry, and sets an `HttpOnly`,
   `SameSite=Strict` cookie (`Secure` when served over HTTPS). The frontend never receives a
   long-lived token in JavaScript-readable storage.
4. `POST /api/v1/auth/logout` destroys the session and clears the cookie.

Additional protections:

- `Host` header must match an allowed loopback host (`127.0.0.1`, `localhost`, `[::1]`, plus the
  configured port) to prevent DNS rebinding.
- `Origin` header on state-changing requests and WebSocket upgrades must be the exact loopback
  origin (or absent for same-origin GET where allowed by spec). Cross-origin requests are rejected.
- Mutating requests require `X-Messh-Requested-With: messh` (forces CORS preflight for browsers;
  preflight responses never allow arbitrary origins).
- Session cookie + Origin + custom header together mitigate CSRF; `SameSite=Strict` is required.
- Static web assets served with a strict Content Security Policy, `X-Content-Type-Options: nosniff`,
  frame-ancestors none, and no inline script except hashed/nonce-approved bootstraps if required.

### 5.3 Remote Web Access (Opt-In)

Remote access is disabled by default. Enabling requires explicit config
(`[web] remote_access = true`, explicit bind address, TLS endpoint behind reverse proxy, and an
application access token hash or external authentication proxy). The server refuses to bind a
non-loopback address without TLS termination assumption documented and application auth configured.
The browser-based access boundary is documented in
[../security/web-security.md](../security/web-security.md): a compromised browser or frontend with
an authorized session can access terminal data and permitted operations.

## 6. Authorization

- The daemon serves a single local OS user's data. Any client authenticated as that user through
  local IPC has owner authority over hosts, sessions, vault (subject to vault unlock), and settings.
- Loopback browser sessions are created only through the bootstrap flow initiated by that user and
  carry the same owner authority while active, subject to CSRF/origin checks.
- Extensions are separate principals with scoped capability grants; they never receive the owner
  token and cannot call the owner API directly.
- Request handlers enforce resource ownership and state checks (for example attachment ids, session
  ids, input ownership, vault lock state, approval requirements).
- Sensitive operations still require explicit confirmation (host-key override, key export, vault
  key rotation, destructive SFTP, extension grants, nxa actions) independent of transport auth.

## 7. Protocol and Streaming Rules

- Base path `/api/v1`; version announced in `/api/v1/info` and checked by clients. Additive changes
  are backward compatible; breaking changes create `/api/v2` with a transition period.
- JSON request/response bodies use UTF-8 `application/json`; errors use the documented error
  envelope with stable codes.
- Request limits: body size default 1 MiB (large uploads use the SFTP transfer streaming endpoints),
  header limits, URL length limits. Oversized requests return `payload_too_large`.
- Rate limits: authentication bootstrap/unlock attempts and expensive operations are rate-limited;
  bulk read endpoints have generous but bounded limits. Responses return `rate_limited` with retry
  guidance.
- Streaming:
  - Terminal byte stream uses binary WebSocket frames with credit-based flow control (see
    [../specifications/terminal-stream.md](../specifications/terminal-stream.md)).
  - File upload/download uses chunked HTTP endpoints or WebSocket transfer streams with progress
    events and cancellation; never buffered whole-file in memory.
  - Event subscriptions use WebSocket text frames with JSON envelopes and bounded per-connection
    queues; slow subscribers are disconnected/resynced rather than growing memory.
- Cancellation: long-running operations return an operation id where appropriate and accept
  cancellation requests; disconnecting a client cancels client-scoped operations unless explicitly
  daemon-owned (sessions, transfers requested as persistent).

## 8. Desktop (Tauri) Boundary

- The Tauri Rust layer starts/connects to the daemon, receives the loopback endpoint + bootstrap
  token, and passes only that to the webview through a narrowly scoped command (for example
  `get_api_bootstrap`). It exposes no generic HTTP proxy, shell, filesystem, or process execution
  commands to the webview.
- Tauri capabilities/allowlist include only required plugins (dialogs for file selection, window
  management, opener restricted to validated external URLs). No shell plugin, no unrestricted fs
  plugin, no updater without signed process.
- The shared frontend talks to the local API like the browser frontend; the security boundary is
  the loopback endpoint plus Tauri's webview origin. CSP and navigation restrictions prevent loading
  arbitrary remote origins.
- Compromise of the webview is equivalent to compromise of an authorized frontend session; the
  daemon still enforces API-level authorization and confirmation requirements.

## 9. Error Handling and Compatibility

- Unknown endpoints return `not_found`; unsupported methods return `method_not_allowed`; malformed
  JSON returns `invalid_request`.
- Unsupported protocol major version returns `unsupported_api_version` with supported versions.
- Connection closing/changes: clients handle daemon restart by reconnecting and reconciling state;
  in-flight requests fail with `daemon_unavailable`/`connection_closed`.
- Backpressure rules apply to both request bodies and WS streams; no unbounded per-connection
  buffers.

## 10. Testing Requirements

- UDS/named-pipe auth tests: missing/wrong token rejected, peer UID check where available, socket
  permissions.
- Loopback tests: bootstrap single use/expiry, cookie attributes, Origin/Host rejection (including
  DNS rebinding simulation with Host headers), CSRF header requirement, CSP headers, logout.
- Request limits and rate limits; malformed frame handling; oversized WS messages.
- Slow WebSocket consumer tests verifying bounded memory and disconnect/gap behavior.
- Protocol version mismatch tests.
- Desktop capability configuration tests verifying no shell/fs permissions are exposed.
