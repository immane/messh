# Component Design

This document defines the responsibilities, interfaces, and boundaries of each workspace component.
Names are the intended crate/package names; file-level modules are established during
implementation without creating empty crates.

## 1. `messh-core` (`crates/core`)

**Responsibility:** UI-independent domain model and application orchestration.

**Modules:**

- `domain`: entities and value objects (host, group, tag, identity, known host, snippet, workspace,
  theme, sync status, conflict, audit record), validation rules, IDs, revisions.
- `config`: `config.toml` loading/validation, defaults, settings precedence, path resolution.
- `services`: host/identity/snippet/workspace services, import/export, search, known-host policy.
- `session`: session manager, state machine, ring buffer, input ownership, resize arbitration,
  attachment registry, event emission.
- `events`: event envelope types, subscription filters, bounded replay buffer.
- `ssh`: transport traits (`SshBackend`, `SshSession`, `SftpClient`, `AuthMethod`,
  `HostKeyVerifier`, `ExecRequest/Result`) implemented by `messh-ssh`.
- `secret`: interfaces to vault (`SecretProvider`, typed secret handles) that never expose raw keys
  to upper layers except the SSH engine connection setup path.
- `extensions`: manifest types, capability definitions, permission store interface, audit interface.
- `errors`: typed domain errors mapped to stable API error codes.

**Depends on:** `serde`, `uuid`, `thiserror`, `tokio` (sync primitives), `tracing`, time utilities.
**Must not depend on:** Axum, Tauri, Ratatui, SQLx query details, React.

**Key interfaces:**

```rust
pub trait SshBackend: Send + Sync {
    async fn connect(&self, request: ConnectRequest) -> Result<Box<dyn SshConnection>, SshError>;
}

pub trait SshConnection: Send {
    async fn authenticate(&mut self, auth: AuthAttempt) -> Result<(), SshError>;
    async fn open_shell(&self, pty: PtyRequest) -> Result<Arc<dyn ShellChannel>, SshError>;
    async fn execute(&self, request: ExecRequest) -> Result<ExecHandle, SshError>;
    async fn open_sftp(&self) -> Result<Arc<dyn SftpClient>, SshError>;
    async fn disconnect(self: Box<Self>) -> Result<(), SshError>;
}
```

Exact trait shapes are refined during implementation; the abstraction must permit a future OpenSSH
backend and must not leak russh types outside `messh-ssh`.

## 2. `messh-ssh` (`crates/ssh`)

**Responsibility:** Concrete SSH transport engine.

- `russh` backend implementing `SshBackend`.
- Authentication orchestration: password, public key, passphrase-protected key, agent,
  keyboard-interactive prompts/callbacks, ordering and retry policy.
- Host key verification checks and known-host lookup through a core-provided policy callback; it
  never bypasses verification.
- Shell/PTY channels, exec with stdout/stderr separation and exit status, resize, keepalive,
  cancellation, graceful disconnect.
- SFTP client implementation (via `russh-sftp`) behind `SftpClient` with path validation.
- Jump host and forwarding support added in G7 behind the same abstraction.
- Reserved `OpenSshBackend` module boundary (not implemented until justified).

**Security constraints:** No secret logging, no silent host-key acceptance, agent forwarding off by
default, bounded packet/channel handling, cleanup on drop.

## 3. `messh-vault` (`crates/vault`)

**Responsibility:** Cryptographic vault subsystem.

- Vault envelope parsing/serialization, format versioning and migration.
- Argon2id KDF with parameter calibration and upgrade policy.
- VMK generation, wrapping, rewrapping (password change), recovery key wrapping.
- Record encryption/decryption with HKDF-derived keys, random 24-byte nonces, AAD binding metadata.
- Backup container encryption/decryption.
- Key rotation orchestration API (record re-encryption callback supplied by store).
- OS keychain integration behind a trait with platform-specific implementations.
- Best-effort secret memory handling (`secrecy`, `zeroize`), lock state machine, rate limiting of
  failed unlock attempts.

**Must not:** expose VMK or raw private keys in serializable API types, log secrets, or claim
guaranteed memory erasure.

## 4. `messh-store` (`crates/store`)

**Responsibility:** Local persistence.

- SQLite (SQLx) connection pool with WAL, foreign keys, busy timeout.
- Versioned migrations applied transactionally at startup; migration tests from each historical
  schema fixture.
- Repositories for hosts, groups, tags, identities metadata, known hosts, snippets, workspaces,
  themes, settings, sync providers/state/conflicts, devices, extensions, audit log, and encrypted
  vault records.
- Encryption boundary: secret columns live only in `vault_records` as AEAD ciphertext; the store
  does not decrypt.
- Transaction helpers for multi-table updates and revision/tombstone consistency.
- Backup/restore snapshot helpers using SQLite online backup where available plus vault header
  export handled by vault.

**Data location:** resolved by core paths; see [../specifications/configuration.md](../specifications/configuration.md).

## 5. `messh-sync` (`crates/sync`)

**Responsibility:** User-owned encrypted synchronization.

- Encrypted object/manifest envelopes, HKDF-derived keys from VMK.
- Device identity and per-device head management; trusted checkpoints for rollback detection.
- Provider trait (`StorageProvider`) and capability negotiation; implementations: local folder,
  GitHub Gist, Google Drive, WebDAV.
- Pull/push/run planner: list remote heads/objects, download missing objects, verify, merge with
  local state, create new immutable objects and device head.
- Merge and conflict engine: three-way merge for safe fields, conflict records/copies for
  credentials and keys, tombstones, GC with retention.
- Provider authentication helpers (OAuth token storage references resolved through vault, never
  written to config). OAuth flows live behind a trait so CLI/UI can drive them.
- Retry/backoff, rate-limit handling, partial-failure recovery.

**Boundary:** `messh-sync` does not depend on UI or specific provider SDKs; HTTP is isolated in
provider modules; secret values are requested from the vault via opaque references.

## 6. `messh-server` (`crates/server`)

**Responsibility:** Daemon process and all network/IPC surfaces.

- Daemon lifecycle: single-instance lock, socket/pipe creation, token generation, signal handling,
  graceful shutdown, version handshake.
- Local IPC listener (Unix domain socket or Windows named pipe) serving the HTTP/1.1 API and
  WebSocket upgrades.
- Loopback HTTP/WS listener for `messh web` and desktop; bootstrap token to session cookie exchange.
- Authentication, authorization, Origin/Host validation, CSP/security headers for static assets,
  request size limits, rate limits.
- Route handlers mapping to core services; no business logic embedded in handlers.
- WebSocket session terminal streaming with flow-control credits; event subscription with bounded
  queues.
- Extension host process management and JSON-RPC transport; permission enforcement in coordination
  with core.
- Static web asset serving in production; Vite dev server proxy in development.

## 7. `messh-cli` (`crates/cli`)

**Responsibility:** Command-line interface.

- Clap command tree matching [../specifications/api.md](../specifications/api.md) and the master
  command list.
- Client selection: use daemon via local IPC when available (unless `--embedded` is specified and
  supported); start embedded core for one-shot operations.
- Human-readable and `--json` output, stable exit codes, shell completion generation, non-interactive
  modes, prompts only when a TTY is attached and confirmation is required.
- Never accepts passwords or private keys as command-line arguments; reads from TTY prompts,
  environment-allowed file descriptors per documented safe mechanisms, or OS keychain/agent.

## 8. `messh-tui` (`crates/tui`)

**Responsibility:** First-class terminal UI.

- Ratatui application state and screens: host browser, sessions, vault, sync, settings, SFTP,
  command palette, dialogs, notifications.
- Terminal emulation widget (tui-term + vt100 candidate) with theme palette rendering and escape
  sanitization policy coordinated with core settings.
- Keybinding engine, resize handling, panic hook that restores terminal state, optional mouse
  support disabled by default.
- Connects to daemon via local IPC; supports embedded mode for single-process usage when no daemon
  is running (documented behavior).

## 9. `apps/web` and `packages/*`

**Responsibility:** Shared React/TypeScript frontend for web and desktop.

- `apps/web`: application shell, routing-less workspace composition, providers (state, API client,
  theme, i18n, notifications), host/identity/session/sync/vault/SFTP/extension panels.
- `packages/api-client`: typed HTTP/WS client for API v1, terminal binary framing, error mapping,
  token bootstrap, reconnect handling.
- `packages/ui`: design-system components (buttons, inputs, dialogs, command palette, tree, table,
  status bar, tabs) using Tailwind CSS and shadcn/ui primitives.
- `packages/extension-sdk`: TypeScript types and helper runtime for extension messages/panels.

**State:** Zustand for local UI/workspace state; TanStack Query for server data caches and
invalidation driven by API responses and events.

**Terminal:** xterm.js with fit addon, search, web-links restricted, clipboard controls, and
bracketed paste support.

**Docking:** Dockview for workspace layout, persisted as versioned JSON independently of sessions.

## 10. `apps/desktop`

**Responsibility:** Tauri 2 native shell.

- Start/connect to daemon, manage window lifecycle, tray/menu where appropriate.
- Provide a loopback endpoint/token to the webview or a narrow allowlisted proxy to the local API;
  no unrestricted shell/Tauri command capability.
- Native dialogs (file open/save) and OS integration only through explicitly scoped Tauri commands
  and capabilities.
- Packaging, signing, updater metadata (manual release process), platform-specific dependencies.

## 11. `extensions/nxa`

**Responsibility:** Reference out-of-process extension integrating nxa when its interfaces are
verified.

- Speaks the messh extension JSON-RPC protocol.
- Contains an adapter for the actual nxa interface and a mock adapter used in tests until the real
  interface is inspected.
- Uses only granted capability handles; no credential access; surfaces approval requests through
  the extension protocol to the core UI.

## 12. Cross-Cutting Modules

- **Logging:** `tracing` in Rust with redaction layer; frontend logs are dev-only and never include
  credentials or terminal content by default.
- **Errors:** typed errors per crate converted to stable API error codes; user-facing messages avoid
  secret material.
- **Audit:** append-only local records for host-key overrides, vault changes, extension grants,
  command approvals, nxa operations, destructive SFTP operations.
- **Time/IDs:** UUIDv7 IDs; injectable clock/id generator for deterministic tests.
