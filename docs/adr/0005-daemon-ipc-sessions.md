# 0005 — Persistent Daemon, Local IPC, Daemon-Owned Sessions

- **Status:** Accepted

## Context

Users need sessions that survive closing the TUI/web window/desktop app and can be shared between
authorized local frontends. Persistent sessions also enable background transfers and daemon-side
tasks. Security requires only the owning OS user can access local IPC, with authenticated clients.

## Decision

- Run a per-user daemon that owns SSH sessions, PTYs, terminal buffers, transfers, sync jobs,
  extension processes, and background tasks. Frontends (TUI, web UI, desktop webview, CLI attach)
  are clients that attach/detach and do not own session lifetime.
- Transport locally via Unix domain socket (macOS/Linux) or Windows named pipe, directory/socket
  permissions restricted to the owner (0700/0600-style), plus a per-install random token and
  peer-credential checks where the OS supports them. Web UI connects to a loopback HTTP/WS
  endpoint with a single-use bootstrapped HttpOnly session cookie and CSRF/Origin/Host checks
  (see `docs/security/web-security.md`).
- Session manager state machine implements creation/connecting/active/disconnected/terminated,
  multiple attachments with independent cursors, single input owner, observer state, resize
  authority, and credit-based terminal streaming with bounded buffers (see
  `docs/specifications/terminal-stream.md`).
- Event protocol uses sequenced events and resync; terminal data uses dedicated binary stream
  frames; all frames validated and bounded. CLI commands may run embedded (direct core calls) when
  no daemon persistence is needed, with documented rules.
- Daemon lifecycle includes single-instance locking, stale socket cleanup, graceful shutdown, and
  clean session-loss reporting after restart/crash; sessions are not silently resurrected.

## Consequences

- Sessions persist independently of frontends; closing any UI leaves daemon sessions alive.
- Daemon becomes the primary security boundary: IPC/auth/limits/session ownership must be
  implemented and tested carefully; multi-client behavior adds protocol complexity.
- Frontends require connection/reconnect/resync handling and must show ownership/observer state.
- Alternative considered: session ownership per frontend (rejected: closing a client kills
  sessions, violates requirements); separate session server per protocol (rejected: complexity and
  inconsistent behavior).
