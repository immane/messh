# Architecture Overview

## 1. Goals

The architecture must deliver a secure, cross-platform SSH workspace with:

- A UI-independent Rust core owning SSH, sessions, vault, persistence, synchronization, and
  extension permissions.
- Multiple frontends (CLI, TUI, web, desktop) using one versioned local API.
- Local-first operation and persistent daemon sessions.
- Untrusted storage providers and untrusted extensions isolated behind explicit boundaries.
- Replaceable SSH backends and storage providers.
- Bounded memory and predictable resource usage.

## 2. System Context

```text
                    +------------------------------+
                    |  User-owned sync storage     |
                    |  (folder, Gist, Drive,       |
                    |   WebDAV) — untrusted         |
                    +--------------+---------------+
                                   ^ ciphertext only
                                   |
+-----------+   local IPC   +------+----------------------------------+
| CLI       |-------------->|              messh daemon              |
| TUI       |               |  messh-server: API, WS, events, auth   |
| Tauri app |               +------+----------------------------------+
| Browser   |--loopback WS-------->|                                  |
+-----------+               |  messh-core                            |
                            |   - hosts / identities / snippets      |
                            |   - session manager                    |
                            |   - extension host & permissions       |
                            |  messh-ssh   messh-vault  messh-sync   |
                            |  messh-store (SQLite)                  |
                            +------+-------------------+-------------+
                                   |                   |
                          SSH protocol (TCP)     child process
                                   v                   v
                            Remote SSH servers    Extensions (JSON-RPC)
```

The core can also run embedded inside the CLI or TUI process for one-shot operations. GUI clients
use a running daemon so sessions survive frontend closure.

## 3. Trust Boundaries

| Boundary | Side A | Side B | Controls |
| --- | --- | --- | --- |
| Local IPC | Frontend client (same OS user) | daemon | OS socket/named-pipe permissions, peer UID check, per-install bearer token, request validation |
| Browser/WebView | Browser or Tauri WebView | loopback HTTP/WS server | loopback bind, one-time bootstrap token, HttpOnly session cookie, Origin/Host validation, CSP, CSRF defenses |
| SSH | messh core | remote SSH server | host key verification, authentication, bounded parsing, sandboxed terminal output handling |
| Vault | unlocked core memory | local disk | Argon2id + XChaCha20-Poly1305 AEAD, AAD-bound metadata, 0600 file permissions |
| Sync | core | storage provider | client-side encryption; provider sees opaque ciphertext and object keys |
| Extensions | core | extension process | out-of-process IPC, capability grants, default deny, approval, rate/size limits |
| Remote content | remote hosts | UI/AI extension | treated as untrusted data; never grants permissions or executes local commands |

## 4. Logical Components

| Component | Crate/Package | Responsibility |
| --- | --- | --- |
| Core domain and services | `crates/core` (`messh-core`) | Domain models, settings, paths, application services, session manager, event types, extension permissions, search/import logic |
| SSH engine | `crates/ssh` (`messh-ssh`) | Transport abstraction, russh backend, auth, known-host verification integration, PTY/exec/SFTP channels |
| Vault | `crates/vault` (`messh-vault`) | Key hierarchy, Argon2id, key wrapping, AEAD records, recovery, backup format, keychain integration |
| Persistence | `crates/store` (`messh-store`) | SQLite connection pool, migrations, repositories, transactions, corruption checks |
| Synchronization | `crates/sync` (`messh-sync`) | Object model, encryption envelopes, device heads, merge/conflict logic, provider trait and providers |
| Daemon/server | `crates/server` (`messh-server`) | Daemon process, local IPC transports, HTTP API, WebSocket streams/events, authentication, loopback web serving, extension host |
| TUI | `crates/tui` (`messh-tui`) | Ratatui application, terminal widgets, keybindings, themes |
| CLI | `crates/cli` (`messh-cli`) | Clap interface, embedded client, daemon client, JSON output, exit codes |
| Shared frontend | `apps/web`, `packages/*` | React/TypeScript application, API client, UI components, extension SDK |
| Desktop shell | `apps/desktop` | Tauri 2 packaging, window lifecycle, minimal native commands |
| Extensions | `extensions/nxa` | Reference extension and nxa adapter/mock |

The suggested layout in `docs/MASTER_PLAN.md` uses `crates/vault`, `crates/sync`,
`crates/server`, `crates/tui`, `crates/cli`, and `crates/core`. Adding `crates/ssh` (large,
security-sensitive, independently testable) and `crates/store` (persistence isolated from domain
logic) is justified by dependency direction and independent compilation. Crates are only created
when they contain real code and tests.

## 5. Dependency Direction

```text
messh-core  <--- messh-ssh
    ^   ^
    |   +------- messh-vault
    |   +------- messh-store
    |   +------- messh-sync  (uses core traits + vault crypto types)
    |
messh-server (composes core + ssh + vault + store + sync)
    ^
    +--- messh-cli, messh-tui (daemon clients; may embed core for one-shot mode)

apps/web, packages/*  ---HTTP/WS--->  messh-server
apps/desktop          ---Tauri---->  minimal shell ---HTTP/WS---> messh-server
extensions/*          ---JSON-RPC---》“messh-server extension host
```

Rules:

- `messh-core` has no dependency on Axum, Tauri, Ratatui, React, or SQLite implementation details.
- `messh-ssh`, `messh-vault`, `messh-sync`, and `messh-store` depend on core traits/types, never on
  frontend crates.
- `messh-server` is the only crate that opens sockets and composes subsystems for the daemon.
- Frontends never access the filesystem paths of the vault or database directly.

## 6. Operating Modes

1. **Embedded CLI mode:** `messh hosts list`, `messh exec`, `messh vault unlock`, and similar
   one-shot commands open the local store/vault directly, perform the operation, and exit. They do
   not require a daemon.
2. **Daemon mode:** `messh daemon start` (or desktop auto-start) runs the server with persistent
   session ownership. CLI/TUI/web/desktop are clients.
3. **Web mode:** `messh web` ensures a daemon/web endpoint on loopback, opens the browser with a
   one-time bootstrap token, and serves the shared frontend.
4. **Desktop mode:** the Tauri shell starts or connects to a daemon, opens a loopback endpoint with
   a per-launch token for the shared frontend, and provides native dialogs and lifecycle hooks.

Concurrent embedded and daemon access to SQLite is safe via WAL mode and transactional writes, but
vault locking state is per process. To avoid split-brain behavior, mutating CLI commands require the
vault to be unlocked in the process performing the write; when a daemon is running, CLI commands
should proxy through it unless `--embedded` is explicitly passed and safe.

## 7. Core Data Flows

### Connect and Shell

1. Frontend calls `POST /api/v1/sessions` through local IPC/loopback API.
2. Server validates authorization and asks core session manager to create a session.
3. Session manager resolves host and identity, requests secrets from the vault for the single
   connection attempt, and asks the SSH engine to connect.
4. SSH engine verifies host key via known-hosts policy, authenticates, opens a channel and PTY.
5. Output is read into a bounded ring buffer, assigned chunk sequence numbers, and broadcast to
   attachments respecting per-client flow-control credits.
6. On terminate/detach policy, resources are closed and events are emitted.

### Vault Unlock

1. Client sends `POST /api/v1/vault/unlock` with the master password over the authenticated local
   connection.
2. Vault reads `vault.mvh`, derives KEK with Argon2id using stored parameters, unwraps VMK.
3. On success, the VMK lives only in locked memory in the core; decrypted records are served only
   through typed APIs that never return raw private keys.
4. Auto-lock or explicit lock zeroizes key material and closes secret caches.

### Synchronization

1. Sync engine loads encrypted local objects and revision metadata.
2. It pulls remote device heads and immutable objects, decrypts/verifies locally, and merges.
3. New local revisions are encrypted as immutable objects and a new device head is written.
4. Providers only ever receive ciphertext and opaque keys.

### Extension Call

1. Extension sends JSON-RPC request with an opaque capability handle or operation name.
2. Extension host authenticates the extension instance, checks granted capability scopes and
   expiration, enforces rate/size limits, and dispatches to core services.
3. Core performs authorization again for sensitive operations (approval prompts, credential access
   restrictions) and records audit entries for high-impact actions.

## 8. Architectural Constraints

- No unbounded queues or buffers on session output, IPC subscriptions, SFTP transfers, or extension
  messages.
- No public TCP listener by default; loopback only.
- No plaintext secret persistence or logging.
- No raw private key API for frontends or extensions.
- No automatic execution of synced/imported snippets or executable extensions.
- No hidden network calls or telemetry.
- Version every persisted and wire format; reject unknown future major versions safely.

## 9. Related Documents

- [component-design.md](component-design.md)
- [session-management.md](session-management.md)
- [ipc.md](ipc.md)
- [../specifications/api.md](../specifications/api.md)
- [../security/threat-model.md](../security/threat-model.md)
