# Requirements

This document defines functional (FR) and non-functional (NFR) requirements for messh. Each
requirement is testable and maps to roadmap milestones in
[../roadmap/milestones.md](../roadmap/milestones.md). Priority: **MUST** (required for Public Beta),
**SHOULD** (expected unless a documented blocker), **COULD** (reserved).

## 1. Product and Platform Requirements

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-PLAT-01 | MUST | Core functionality works offline without an account or messh service. |
| FR-PLAT-02 | MUST | The shared Rust core does not depend on any UI framework. |
| FR-PLAT-03 | MUST | Applications run in embedded mode (CLI one-shot commands) and persistent daemon mode. |
| FR-PLAT-04 | MUST | Closing a frontend does not terminate daemon-owned sessions. |
| FR-PLAT-05 | MUST | Data directories follow OS conventions and support portable mode via `MESSH_HOME`. |
| FR-PLAT-06 | SHOULD | Builds target macOS ARM64, Linux x86_64, Windows x86_64; other targets are best-effort until CI passes. |
| FR-PLAT-07 | MUST | Existing MIT license is preserved and dependency licenses are verified. |

## 2. Host and Identity Management

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-HOST-01 | MUST | Create, edit, duplicate, delete, search, and list hosts. |
| FR-HOST-02 | MUST | Organize hosts into groups (nested where justified), tags, and favorites. |
| FR-HOST-03 | MUST | Store host icon, color, notes, connection profile, and per-host auth overrides. |
| FR-HOST-04 | MUST | Track recent connections locally. |
| FR-HOST-05 | MUST | Import hosts from OpenSSH `config` and import supported private key formats. |
| FR-HOST-06 | MUST | Export non-sensitive configuration in a documented format. |
| FR-HOST-07 | MUST | Identities are reusable and hosts reference identity identifiers, not duplicated secrets. |
| FR-HOST-08 | MUST | Distinguish exportable software keys, encrypted private keys, external key files, agent identities, hardware-backed identities, and passwords. |
| FR-HOST-09 | MUST | Never export non-exportable credentials. |
| FR-HOST-10 | SHOULD | Support multiple authentication methods per host with explicit ordering. |

## 3. SSH Engine

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-SSH-01 | MUST | Provide a transport abstraction with a native russh backend and a reserved OpenSSH backend interface. |
| FR-SSH-02 | MUST | Support password, public key, passphrase-protected key, SSH agent, and keyboard-interactive authentication. |
| FR-SSH-03 | MUST | Always perform host key verification; never silently accept unknown or changed keys. |
| FR-SSH-04 | MUST | Support interactive shell, PTY allocation, resize, non-interactive exec, exit status, stdout, and stderr. |
| FR-SSH-05 | MUST | Support connection timeout, keepalive, cancellation, and graceful shutdown. |
| FR-SSH-06 | MUST | Support concurrent sessions, IPv4/IPv6, configurable ports, and configurable environment variables where supported. |
| FR-SSH-07 | MUST | Agent forwarding is disabled by default and requires explicit configuration. |
| FR-SSH-08 | MUST | Produce clear, typed errors for authentication, network, protocol, and host verification failures. |
| FR-SSH-09 | SHOULD | Support jump hosts / ProxyJump, local/remote/dynamic port forwarding, certificates, and hardware keys in later milestones. |
| FR-SSH-10 | MUST NOT | Implement a custom SSH protocol implementation. |

## 4. Session Management

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-SESS-01 | MUST | Maintain the documented session state machine and unique session IDs. |
| FR-SESS-02 | MUST | Support concurrent sessions, attach, detach, terminate, and lifecycle events. |
| FR-SESS-03 | MUST | Bounded output buffering with ordered delivery and backpressure; no unbounded queues. |
| FR-SESS-04 | MUST | Explicit single input ownership with transfer/takeover; reject input from non-owners. |
| FR-SESS-05 | MUST | Resize arbitration controlled by the input owner and persisted as session metadata. |
| FR-SESS-06 | MUST | Never replay potentially destructive input after reconnect. |
| FR-SESS-07 | MUST | Clean up SSH channels, PTYs, SFTP handles, and buffers on termination and daemon shutdown. |
| FR-SESS-08 | MUST | Document that daemon restart ends live SSH sessions and that transport reconnect does not restore a remote shell. |

## 5. Terminal Engine

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-TERM-01 | MUST | Web/desktop use xterm.js; TUI uses a compatible emulator (tui-term or justified alternative). |
| FR-TERM-02 | MUST | Support ANSI escapes, UTF-8, CJK, wide/combining characters, true color, alternate screen, cursor movement, resize, scrollback, search, copy/paste, mouse reporting, bracketed paste, and bell configuration. |
| FR-TERM-03 | MUST | Treat terminal output as untrusted; restrict dangerous escape sequences and clipboard operations and never execute local commands from remote output. |
| FR-TERM-04 | MUST | Support configurable fonts, colors, cursor style, and terminal type. |
| FR-TERM-05 | MUST | Test compatibility with bash, zsh, fish, vim, neovim, tmux, htop, less, and common interactive CLIs. |

## 6. SFTP and File Management

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-SFTP-01 | MUST | Directory listing, metadata, upload, download, rename, delete, mkdir, permissions, symlink handling, progress, cancellation, and error recovery. |
| FR-SFTP-02 | MUST | Prevent path traversal and unsafe symlink assumptions. |
| FR-SFTP-03 | MUST | Require explicit confirmation for destructive operations. |
| FR-SFTP-04 | SHOULD | Provide file browsers, drag-and-drop, transfer queue, concurrent transfers, preview, remote editing, search, and context menus. |
| FR-SFTP-05 | MUST | Remote editing detects concurrent modification and never silently overwrites externally changed files (temporary file + safe replacement where supported). |

## 7. Encrypted Credential Vault

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-VAULT-01 | MUST | Store no plaintext secrets in config, logs, or unencrypted database columns. |
| FR-VAULT-02 | MUST | Use Argon2id, a random 256-bit Vault Master Key (VMK), XChaCha20-Poly1305, unique nonces, versioned metadata, and AAD. |
| FR-VAULT-03 | MUST | Support vault create, unlock, lock, password change, recovery key, key rotation, backup, restore, corruption handling, and format migration. |
| FR-VAULT-04 | MUST | Password change rewraps the VMK; key rotation re-encrypts records and is documented as a distinct operation. |
| FR-VAULT-05 | MUST | Optional OS keychain unlock and configurable auto-lock. |
| FR-VAULT-06 | MUST | Never expose raw private keys through ordinary frontend APIs or to extensions. |
| FR-VAULT-07 | MUST | Never claim guaranteed memory erasure beyond best-effort zeroization. |
| FR-VAULT-08 | MUST | Support KDF parameter upgrades with backward-compatible unlock. |

## 8. Synchronization

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-SYNC-01 | MUST | Sync only through user-configured providers; no official messh sync server required. |
| FR-SYNC-02 | MUST | Encrypt all sensitive sync data before it leaves the core; providers are untrusted. |
| FR-SYNC-03 | MUST | Versioned encrypted sync format with stable object IDs, revisions, device IDs, encrypted manifests, immutable objects, tombstones, and conflict records. |
| FR-SYNC-04 | MUST | Do not synchronize the SQLite database file as a single mutable object. |
| FR-SYNC-05 | MUST | Never silently discard conflicting keys/credentials; preserve recoverable copies. |
| FR-SYNC-06 | MUST | Support offline changes, concurrent edits, deletion conflicts, interrupted operations, corrupted remote data, rate limits, and provider migration. |
| FR-SYNC-07 | MUST | Implement Local Folder and GitHub Gist providers first; then Google Drive and WebDAV. |
| FR-SYNC-08 | MUST | Adapt to provider capabilities and not claim concurrency guarantees a provider cannot provide. |
| FR-SYNC-09 | MUST | Gist receives ciphertext only; secret Gists are treated as potentially public. |
| FR-SYNC-10 | MUST | Device removal is not credential revocation; require key rotation on server side when compromised. |
| FR-SYNC-11 | MUST | Configurable sync categories; exclude terminal history, recordings, caches, OAuth tokens, hardware keys, and device-local extension permissions by default. |
| FR-SYNC-12 | SHOULD | Rollback detection using trusted local checkpoints, with documented limits for newly enrolled devices. |
| FR-SYNC-13 | MUST | Define tombstone retention and garbage collection. |

## 9. Workspace, Themes, and Customization

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-WORK-01 | MUST | Dockable workspace with horizontal/vertical/nested splits, tabs, drag/drop docking, resize, hide/restore panels. |
| FR-WORK-02 | MUST | Save, restore, import, and export versioned workspaces; handle missing panel types gracefully. |
| FR-WORK-03 | MUST | Store layout state independently of live session state. |
| FR-WORK-04 | MUST | Panel types: terminal, host browser, SFTP browser, file editor, transfer queue, snippets, connection info, session manager, monitoring, logs, sync status, extension panel, nxa panel. |
| FR-THEME-01 | MUST | Separate application and terminal themes with CSS variables/structured definitions. |
| FR-THEME-02 | MUST | Built-in light and dark themes; theme import/export with validation; no executable JS in themes. |
| FR-THEME-03 | MUST | Customize colors, fonts, cursor, density, borders, sidebar, status bar, and keybindings. |

## 10. Snippets

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-SNIP-01 | MUST | Snippet groups, tags, search, favorites, parameter placeholders, host-specific/global scope. |
| FR-SNIP-02 | MUST | Distinguish insert-from-execute; preview before execution; confirm potentially destructive snippets. |
| FR-SNIP-03 | MUST | Never automatically execute imported or synchronized snippets. |

## 11. Extensions and nxa

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-EXT-01 | MUST | Out-of-process extension architecture with JSON-RPC over authenticated local IPC; no unrestricted native plugin ABI. |
| FR-EXT-02 | MUST | Extension manifest, stable IDs, protocol versioning, capability declarations, lifecycle, error isolation, and resource limits. |
| FR-EXT-03 | MUST | Capability-based permissions enforced by the core; default deny; per-host/session/time scopes; revocation. |
| FR-EXT-04 | MUST | Separate declarative and executable extensions; never auto-install or auto-activate executable extensions from synced metadata. |
| FR-EXT-05 | MUST | Document process isolation limits and platform sandboxing status. |
| FR-NXA-01 | MUST | nxa integration is optional and never required for core SSH functionality. |
| FR-NXA-02 | MUST | Never give nxa raw keys or passwords; use scoped opaque capability handles. |
| FR-NXA-03 | MUST | Explicit user authorization, host/session scoping, time limits, command/file approval, cancellation, audit, and revocation. |
| FR-NXA-04 | MUST | Treat remote output/logs/files as untrusted prompt-injection content that cannot grant permissions. |
| FR-NXA-05 | MUST | If nxa interfaces are unavailable, implement and test a mock adapter and document the blocker. |

## 12. Interfaces

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-IFACE-01 | MUST | CLI supports the documented command set, human and JSON output, meaningful exit codes, completions, and non-interactive use. |
| FR-IFACE-02 | MUST | Never require passwords or private keys as command-line arguments. |
| FR-IFACE-03 | MUST | TUI provides host browser/search/groups, connection dialogs, tabs/splits, command palette, session switching, status bar, themes, keybindings, vault, sync, notifications, and basic SFTP. |
| FR-IFACE-04 | MUST | TUI restores terminal state on normal shutdown, errors, and recoverable panics; works without mouse input. |
| FR-IFACE-05 | MUST | Web and desktop share one React/TypeScript frontend; desktop uses Tauri 2 with minimal capabilities. |
| FR-IFACE-06 | MUST | Desktop frontend does not receive unrestricted shell execution via Tauri commands. |
| FR-IFACE-07 | MUST | UI is compact, high-density, keyboard-friendly, responsive, and avoids generic dashboard aesthetics. |

## 13. Internationalization and Accessibility

| ID | Priority | Requirement |
| --- | --- | --- |
| FR-I18N-01 | MUST | Graphical UI strings are externalized and ready for translation; English is initial. |
| FR-I18N-02 | SHOULD | Reserve Simplified Chinese, Traditional Chinese, and Japanese. |
| NFR-A11Y-01 | MUST | Keyboard-only navigation, screen reader labels, focus visibility, accessible contrast, reduced motion, and configurable font sizes. |
| NFR-A11Y-02 | MUST | Unicode and CJK terminal compatibility including IME input in graphical terminals. |

## 14. Non-Functional Requirements

### Security

| ID | Requirement |
| --- | --- |
| NFR-SEC-01 | Web server binds to loopback only by default; remote access requires explicit configuration with TLS and authentication. |
| NFR-SEC-02 | Authenticated API/WebSocket, Origin and Host validation, CSP, CSRF protections, request size limits, and rate limits. |
| NFR-SEC-03 | Local IPC permits only the owning OS user and requires a per-install token. |
| NFR-SEC-04 | Credentials, tokens, and secrets are redacted from logs and errors. |
| NFR-SEC-05 | Extension permissions denied by default and enforced by the core. |
| NFR-SEC-06 | Sensitive actions require explicit confirmation. |
| NFR-SEC-07 | Bounded resource usage for sessions, buffers, transfers, extensions, and requests. |

### Reliability

| ID | Requirement |
| --- | --- |
| NFR-REL-01 | Session cleanup on error, cancellation, and daemon shutdown. |
| NFR-REL-02 | SQLite transactions, migrations, backups, corruption detection, and recovery guidance. |
| NFR-REL-03 | Interrupted sync operations leave recoverable state and never corrupt local data. |
| NFR-REL-04 | Regression tests cover every fixed security or data-loss bug. |

### Performance

| ID | Requirement |
| --- | --- |
| NFR-PERF-01 | Measure startup, connection overhead, input latency, rendering throughput, idle CPU, memory per session, SFTP throughput, vault unlock, and sync latency before setting targets. |
| NFR-PERF-02 | No blocking operations on async runtimes; use event-driven mechanisms instead of polling. |
| NFR-PERF-03 | Do not invent benchmark results; record measurements with environment and method. |

### Compatibility and Maintainability

| ID | Requirement |
| --- | --- |
| NFR-COMPAT-01 | Platform-specific behavior isolated behind interfaces; no unnecessary Unix-only dependency. |
| NFR-COMPAT-02 | Do not claim a platform supported until builds and tests pass in CI. |
| NFR-MAINT-01 | Versioned APIs, migration paths for persisted formats, and ADRs for significant decisions. |
| NFR-MAINT-02 | Testing, linting, formatting, dependency audits, and CI quality gates are mandatory. |
