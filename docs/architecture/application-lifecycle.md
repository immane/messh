# Application Lifecycle

## 1. Processes and Modes

| Process | Started by | Lifetime | Notes |
| --- | --- | --- | --- |
| Daemon (`messh daemon start`) | User, desktop shell, or service manager | Long-running until explicit stop or idle policy | Owns sessions, local IPC, optional loopback web endpoint |
| CLI one-shot (`messh ...`) | User/script | Command duration | Connects to daemon when present; otherwise embedded core |
| TUI (`messh tui`) | User | Until quit | Daemon client; embedded fallback documented |
| Web server (`messh web`) | User | Until stopped with daemon | Uses daemon API; serves static frontend on loopback |
| Desktop app | User | Until window/app closes | Connects/starts daemon; closing window does not kill daemon sessions |
| Extension process | Daemon extension host | While enabled/active | Out of process, killed on disable/revocation/shutdown |

## 2. Daemon Startup

1. Resolve paths (`MESSH_HOME` portable override, OS config/data/cache/runtime/log dirs).
2. Ensure directories exist with restrictive permissions (config/data 0700 on Unix, socket dir
   0700, secret files 0600).
3. Acquire single-instance lock in runtime/data dir. If another daemon is running, either exit with
   a clear message (CLI) or connect to the existing endpoint (TUI/desktop) after verifying protocol
   version compatibility.
4. Load and validate `config.toml`; unknown keys warn, invalid values fail with actionable errors.
5. Initialize logging (`tracing`, redaction, no secrets), open SQLite, run pending migrations in a
   transaction.
6. Load vault header state (locked by default; keychain unlock if explicitly configured and
   available).
7. Bind local IPC endpoint (UDS at `<runtime>/daemon.sock` mode 0600, or Windows named pipe
   `\\.\pipe\messh-daemon-v1`). Generate or load per-install IPC token (0600) and verify peer UID.
8. If configured/requested, bind loopback web endpoint (`127.0.0.1` / `::1` only unless explicit
   remote config provides TLS and auth). Generate per-launch bootstrap token.
9. Start event bus, session manager (no restored live sessions), sync scheduler (only if configured
   and unlocked), extension host (does not auto-start executable extensions unless explicitly
   enabled).
10. Emit `daemon.ready` and write readiness information for CLI/TUI.

## 3. Daemon Shutdown

Triggers: `messh daemon stop`, `POST /api/v1/daemon/shutdown` (authorized), SIGINT/SIGTERM, OS
session end, unrecoverable fatal error.

Ordered shutdown:

1. Stop accepting new API requests/connections; return `daemon_shutting_down` to in-flight
   mutations as appropriate.
2. Mark sessions `Disconnecting`; close SFTP handles and transfers cleanly; send SSH disconnect and
   terminate channels with a short bounded timeout (for example 3–5 seconds per session, bounded
   overall).
3. Stop extension processes: send shutdown request, then kill after timeout.
4. Flush audit records and database WAL checkpoints; lock vault (zeroize keys).
5. Remove socket/pipe and lock files; remove runtime token.
6. Emit final event where possible and exit 0 (or non-zero for fatal errors).

A forced termination (`SIGKILL`, power loss) must not corrupt SQLite (WAL + transactions) or the
vault file (atomic write + rename with fsync where practical). Live sessions are lost by design.

## 4. Frontend Connection Lifecycle

1. Client discovers endpoint (default path/pipe or `MESSH_DAEMON_SOCKET`).
2. Performs `GET /api/v1/info` to check protocol version and daemon status.
3. Authenticates: local IPC bearer token; web/desktop uses bootstrap token exchanged for session
   cookie (or bearer for clients). Local TCP without bootstrap is rejected unless explicitly
   configured.
4. Subscribes to events and restores UI state from API (hosts, settings, sessions).
5. On disconnect, client retries with backoff and resubscribes; it must not buffer unbounded input
   or auto-replay input. Sessions continue in daemon; UI reconciles session list and attaches
   fresh.
6. On daemon protocol mismatch, client shows an actionable error and does not attempt
   best-effort incompatible calls.

## 5. Frontend Closure and Crashes

- Closing TUI/web/desktop disconnects attachments. Sessions remain owned by the daemon; attached
  count drops; input ownership is released or reassigned per session policy
  (see [session-management.md](session-management.md)).
- A crashed frontend is detected by socket/WS close. The daemon cleans up its attachments, terminal
  subscriptions, and any temporary UI-scoped capability grants. It never terminates sessions solely
  because a frontend crashed.

## 6. Session Recovery Boundaries

- Reconnecting a transport after a network drop is distinct from restoring a remote shell. The SSH
  protocol does not provide transparent shell restoration; after transport failure the session is
  `Failed` unless a future explicitly-supported persistence wrapper (for example tmux) is used.
- Workspace layouts persist separately from sessions. On restore after daemon restart, missing
  sessions produce placeholder panels with "Reconnect" actions; no automatic input is sent.

## 7. Vault Lifecycle Events

- Vault starts locked even if the database is open. Commands needing secrets fail with
  `vault_locked` and prompt unlock.
- Auto-lock timer resets on authorized API activity that uses the vault; configurable timeout,
  default 15 minutes. Lock on explicit request, idle timeout, and optionally on OS suspend signals
  where available.
- Locking drops decrypted secret caches and zeroizes key material; sessions already authenticated
  remain connected (they do not need the vault again), but new connections/key operations require
  unlock.
- Keychain unlock is opt-in; failure falls back to password prompt without deleting the vault.

## 8. Updates and Upgrades

- Binary upgrades must tolerate older database schema by running migrations at startup. Downgrades
  are unsupported; a backup is recommended before major updates.
- Vault format versions are upgraded in place only through an explicit migration that verifies the
  old envelope before writing the new one, leaving the old file recoverable on failure.
- Workspace/sync formats carry version fields; unknown newer versions are refused with a clear
  error rather than silently overwritten.
- Desktop/web assets are versioned with the binary; no remote auto-update is implemented without a
  signed release process.

## 9. Crash and Failure Handling

| Failure | Expected Behavior |
| --- | --- |
| Frontend crash | Daemon cleans attachment; session continues |
| Daemon crash | SQLite WAL recovers on restart; vault file intact; sessions lost; UI offers reconnect |
| SSH server disconnect | Session transitions to `Disconnecting`/`Failed`; output consumer notified; no input replay |
| Sync interruption | Remote immutable objects may be partially present; next run lists and reuses/reuploads safely; local state remains transactional |
| Disk full | Writes fail atomically; database transaction rolls back; vault updates do not leave partial header |
| Extension crash | Host marks extension failed, isolates error, cleans pending requests; core unaffected |
| Web server port conflict | `messh web` reports error with port/bind details; daemon IPC remains functional |
| Invalid config | Startup fails with file/line context; `messh doctor` highlights invalid keys |
