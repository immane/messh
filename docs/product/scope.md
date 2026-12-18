# Scope

This document defines what messh delivers for Public Beta, what is explicitly out of scope, and
how scope changes are controlled.

## 1. Public Beta In Scope

### Core and SSH

- Shared Rust application core, embedded and daemon operation.
- russh-based SSH backend behind a transport abstraction, with a reserved OpenSSH backend interface.
- Password, public key, passphrase-protected key, agent, and keyboard-interactive authentication.
- Strict host key verification and known-hosts management.
- Interactive shell, PTY, resize, non-interactive exec, exit status, stdout/stderr.
- Connection timeouts, keepalive, cancellation, graceful shutdown, concurrent sessions.

### Local Data, Vault, and Sync

- SQLite persistence with migrations.
- Host/group/tag/identity/known-host/snippet/workspace/theme records.
- Encrypted vault with Argon2id, random 256-bit VMK, XChaCha20-Poly1305, recovery key, backup and
  restore, key rotation, optional keychain unlock, auto-lock.
- Encrypted synchronization with device-scoped immutable manifests and objects.
- Local Folder, GitHub Gist, Google Drive, and WebDAV providers.
- Conflict preservation and resolution UI, device enrollment, tombstones and GC.

### Interfaces

- CLI with host, identity, session, exec, daemon, web, vault, sync, doctor, and version commands.
- First-class TUI with host browser, sessions, tabs/splits, command palette, vault, sync, SFTP basics.
- Shared React/TypeScript frontend for web and Tauri desktop.
- Dockable workspace, multiple saved layouts, themes, keybindings, command palette, status bar.
- SFTP browser and transfer queue, jump hosts and port forwarding (G7).
- Snippets, local terminal, OpenSSH import/export.

### Extensions and AI

- Out-of-process extension system with JSON-RPC, manifests, capability permissions, SDK.
- Optional nxa integration through an extension adapter with explicit authorization and audit.
- Mock nxa adapter if real interfaces are unavailable.

### Platform and Quality

- macOS ARM64, Linux x86_64, Windows x86_64 as primary targets; additional targets best-effort.
- CI, unit/integration/frontend/e2e tests, security checks, packaging, release documentation.
- English UI; i18n structure ready for zh-Hans, zh-Hant, ja.

## 2. Explicitly Out of Scope for Public Beta

- Messh-hosted accounts, cloud sync service, billing, or subscriptions.
- Team/enterprise administration, SSO management, shared vaults, role-based team access.
- Social features, public snippet sharing, extension marketplace.
- Mobile native applications.
- Embedded LLM inference or an agent reasoning engine.
- Full IDE / language server platform.
- Kubernetes or microservice infrastructure.
- Custom SSH protocol, cryptographic primitives, terminal emulator, or docking engine.
- Unrestricted native plugin ABI.
- Complex CRDT or distributed consensus implementation.

## 3. Deferred but Reserved

- Additional storage providers (S3-compatible, Dropbox, OneDrive, Git repositories, self-hosted).
- Remote session persistence via tmux/exec wrappers.
- SSH certificates, hardware security keys, ProxyCommand through an explicitly trusted backend,
  connection multiplexing, advanced OpenSSH backend.
- Detached windows where practical.
- Community theme distribution.
- Scheduled/multi-host automation workflows.
- Mobile clients.

## 4. Scope Control Rules

1. New features require a requirement ID, milestone placement, acceptance criteria, and tests
   before implementation begins.
2. Security-relevant changes require threat-model review and documentation updates.
3. Do not add a mandatory network dependency or account system.
4. Do not build a custom implementation of a mature library unless an ADR documents why existing
   solutions are unsuitable.
5. Prefer vertical slices that deliver working, testable behavior over speculative scaffolding.
6. Do not create empty crates or packages merely to match the suggested repository layout.
7. Record significant decisions and assumptions in ADRs.

## 5. Assumptions

- Users have local filesystem access and control of their chosen sync storage.
- Standard OpenSSH servers (and compatible servers) are the interoperability target.
- The current development platform is macOS ARM64 (observed January 2026 environment); Linux and
  Windows are validated in CI before being claimed as supported.
- The existing MIT license is retained.
- nxa external APIs are not yet verified; the integration contract is developed against a mock
  adapter until inspected.

## 6. Product Completion Rule

A feature is not in scope-complete status merely because code exists. It must satisfy its
acceptance criteria, pass tests, handle errors and security requirements, be integrated into the
application, update documentation, and have a Git commit. Placeholder or mocked production behavior
does not count as complete; mocks are allowed only for tests and documented unavailable external
integrations such as nxa.
