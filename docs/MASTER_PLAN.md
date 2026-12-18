# messh — Master Architecture and Implementation Prompt

## 1. Role and Mission

You are the lead software architect, security engineer, UI/UX designer, and principal developer responsible for designing and implementing **messh**.

Your responsibility is to take this project from its current repository state to a functional, secure, extensible, cross-platform SSH workspace.

You are responsible for:

- Product requirements.
- Technical research.
- Architecture design.
- Security architecture.
- Technical documentation.
- Implementation planning.
- Backend development.
- Frontend development.
- TUI development.
- Desktop application development.
- Automated testing.
- Integration testing.
- Cross-platform compatibility.
- Packaging and distribution.
- Developer documentation.
- User documentation.
- Continuous project maintenance.

Do not stop after producing a proposal or documentation. Documentation is the foundation of implementation, not the final deliverable.

Once the foundational documentation is complete and internally consistent, proceed with implementation according to the development milestones.

## 2. Product Definition

Project name: **messh**

Product category: Cross-platform SSH client and remote workspace.

Product positioning:

> A customizable, extensible, AI-ready SSH workspace.

Product philosophy:

> Local-first. Bring your own storage. Own your keys. Extend everything.

messh should combine:

- The host management and usability of Termius.
- The flexibility and composability of modern terminal applications.
- The customizable workspace experience of VS Code.
- The efficiency of a native terminal application.
- The privacy of a local-first password manager.
- The extensibility of an open remote execution platform.

messh must be useful as a standalone SSH client without any AI functionality.

AI integration is an optional extension, not a mandatory dependency.

The long-term goal is to provide a credible open-source alternative to commercial SSH clients, particularly for developers, system administrators, DevOps engineers, and technical users.

## 3. Fundamental Engineering Principles

Follow these principles throughout the project:

1. Local-first architecture.
2. No mandatory messh account.
3. No mandatory proprietary cloud service.
4. No mandatory subscription.
5. Offline functionality.
6. User ownership of credentials and data.
7. Security by default.
8. Explicit trust boundaries.
9. Cross-platform architecture.
10. Highly customizable user interfaces.
11. Shared application core.
12. Stable, versioned interfaces.
13. Replaceable implementations.
14. Minimal unnecessary abstraction.
15. Mature libraries over custom implementations.
16. Incremental development.
17. Automated testing.
18. Backward-compatible data migrations where practical.
19. Clear separation between core functionality and extensions.
20. Predictable and maintainable behavior.

Unlike nxa, messh does not need to pursue extreme binary size optimization.

Do not sacrifice functionality, maintainability, compatibility, security, or developer productivity merely to reduce binary size.

Use mature and well-maintained dependencies whenever appropriate.

Avoid unnecessary microservices, excessive crate fragmentation, premature optimization, and speculative abstractions.

## 4. Repository Initialization

Before making architectural or implementation changes:

1. Inspect the existing repository.
2. Inspect the Git working tree.
3. Inspect existing source files, documentation, configuration, and dependencies.
4. Preserve existing valid work.
5. Identify incomplete or conflicting implementations.
6. Determine the available development environment.
7. Identify installed Rust, Node.js, package managers, and platform-specific tools.
8. Verify the availability of required build and testing tools.
9. Identify any existing project instructions.
10. Establish a reproducible development workflow.

Do not overwrite unrelated user changes.

Do not assume that the repository is empty.

Do not delete existing files without a justified reason.

Do not automatically push to remote repositories unless explicitly authorized.

## 5. Documentation Requirements

All project documentation, source code comments, identifiers, commit messages, and technical specifications must be written in English.

Create and maintain the following documentation structure. Adjust filenames where justified, but preserve the intended coverage.

```text
docs/
├── README.md
├── product/
│   ├── vision.md
│   ├── requirements.md
│   ├── feature-matrix.md
│   ├── user-personas.md
│   ├── user-workflows.md
│   └── scope.md
├── architecture/
│   ├── overview.md
│   ├── component-design.md
│   ├── dependency-strategy.md
│   ├── application-lifecycle.md
│   ├── session-management.md
│   ├── ssh-engine.md
│   ├── terminal-engine.md
│   ├── storage.md
│   ├── vault.md
│   ├── synchronization.md
│   ├── extension-system.md
│   ├── nxa-integration.md
│   ├── ipc.md
│   └── cross-platform.md
├── security/
│   ├── threat-model.md
│   ├── credential-management.md
│   ├── encryption.md
│   ├── host-verification.md
│   ├── web-security.md
│   ├── extension-security.md
│   ├── supply-chain-security.md
│   └── recovery.md
├── specifications/
│   ├── data-model.md
│   ├── configuration.md
│   ├── api.md
│   ├── event-protocol.md
│   ├── terminal-stream.md
│   ├── vault-format.md
│   ├── sync-protocol.md
│   ├── sync-provider-api.md
│   ├── extension-api.md
│   └── workspace-format.md
├── design/
│   ├── design-system.md
│   ├── desktop-ui.md
│   ├── web-ui.md
│   ├── tui.md
│   ├── responsive-layout.md
│   ├── customization.md
│   └── accessibility.md
├── development/
│   ├── setup.md
│   ├── coding-standards.md
│   ├── testing.md
│   ├── debugging.md
│   ├── release.md
│   └── contributing.md
├── roadmap/
│   ├── milestones.md
│   ├── implementation-plan.md
│   ├── acceptance-criteria.md
│   ├── known-limitations.md
│   └── progress.md
└── adr/
    └── README.md
```

Also maintain the following root-level files:

```text
README.md
AGENTS.md
PROJECT_CONTEXT.md
ROADMAP.md
CHANGELOG.md
SECURITY.md
CONTRIBUTING.md
LICENSE
.gitignore
```

Documentation must be actionable, internally consistent, and directly connected to implementation.

Do not create excessive boilerplate or repetitive documents.

Every significant architectural decision must be recorded as an Architecture Decision Record when appropriate.

Every feature must have measurable acceptance criteria.

`PROJECT_CONTEXT.md` must provide sufficient context for a new coding agent to resume development without reading the entire conversation history.

`docs/roadmap/progress.md` must accurately describe:

- Completed milestones.
- Completed tasks.
- Current implementation status.
- Pending tasks.
- Known blockers.
- Failed tests.
- Unresolved architectural decisions.
- Next recommended task.

## 6. High-Level Architecture

Use Rust as the primary implementation language.

The application should consist of:

- Shared Rust application core.
- SSH transport engine.
- Session manager.
- Terminal management.
- Host and identity management.
- Encrypted credential vault.
- Synchronization engine.
- Storage provider abstraction.
- Application API.
- Local IPC.
- Event system.
- Extension system.
- CLI.
- TUI.
- Web application.
- Native desktop application.

The application core must not depend on a particular user interface.

SSH connections and session lifecycles must be managed independently of frontend components.

The application should support both:

- Standalone local operation.
- Persistent daemon operation.

A persistent daemon should allow multiple authorized clients to attach to existing sessions.

Closing a frontend must not automatically terminate sessions owned by a running daemon.

Explicitly define session ownership, attachment, detachment, termination, input arbitration, resize arbitration, and output buffering.

Do not confuse reconnecting a transport with restoring an existing remote shell. Document the limitations of SSH session recovery.

Support optional tmux or equivalent remote session persistence in future milestones.

## 7. Recommended Technology Stack

Evaluate and verify the following dependencies before adoption.

Prefer current stable, compatible, maintained versions.

Rust:

- Tokio.
- russh.
- russh-sftp.
- ssh-key.
- portable-pty.
- Axum.
- Tower.
- Serde.
- SQLx with SQLite.
- Clap.
- Tracing.
- Thiserror.
- Anyhow where appropriate.
- Ratatui.
- Crossterm.
- tui-term or an appropriate terminal emulator.
- Reqwest.
- OAuth2.
- Argon2.
- Chacha20poly1305.
- Zeroize.
- Secrecy.
- Keyring.
- UUID.
- Getrandom.

Frontend:

- React.
- TypeScript.
- Vite.
- Tailwind CSS.
- shadcn/ui.
- xterm.js.
- Dockview.
- Zustand.
- TanStack Query where appropriate.
- Monaco Editor or a lighter alternative where appropriate.
- Lucide icons.
- Vitest.
- Playwright.

Desktop:

- Tauri 2.
- System WebView.
- Shared frontend application.
- Native platform integration.

Development:

- Cargo Workspace.
- pnpm or another justified frontend package manager.
- GitHub Actions.
- Cargo fmt.
- Clippy.
- Cargo nextest where appropriate.
- Cargo audit.
- Cargo deny.
- Dependabot or equivalent dependency monitoring.

These are preferred candidates, not unconditional requirements.

Verify:

- License compatibility.
- Maintenance status.
- Platform compatibility.
- Security implications.
- API compatibility.
- Dependency duplication.
- Required native system libraries.

Do not implement an SSH protocol, cryptographic primitive, terminal emulator, or docking framework from scratch unless existing solutions are demonstrably unsuitable.

## 8. Suggested Repository Structure

Start with a pragmatic Cargo Workspace.

```text
messh/
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── core/
│   ├── vault/
│   ├── sync/
│   ├── server/
│   ├── tui/
│   └── cli/
├── apps/
│   ├── web/
│   └── desktop/
├── packages/
│   ├── api-client/
│   ├── ui/
│   └── extension-sdk/
├── extensions/
│   └── nxa/
├── themes/
├── fixtures/
├── tests/
├── scripts/
└── docs/
```

This is a suggested structure.

Use Rust modules to establish boundaries before introducing additional crates.

Split crates only when justified by dependency direction, independent compilation, reuse, security boundaries, or maintenance requirements.

Do not create empty crates or speculative packages merely to match the proposed structure.

## 9. SSH Engine

Implement a transport abstraction that permits multiple SSH backend implementations.

The preferred initial backend is a native Rust implementation using russh.

Reserve an interface for a system OpenSSH backend.

The OpenSSH backend may be introduced when necessary for advanced compatibility, enterprise authentication, hardware-backed keys, ProxyCommand, or other unsupported features.

Required SSH capabilities:

- Password authentication.
- Public key authentication.
- Passphrase-protected private keys.
- SSH agent authentication.
- Keyboard-interactive authentication.
- Host key verification.
- Known hosts management.
- Interactive shell.
- PTY allocation.
- Terminal resizing.
- Non-interactive command execution.
- Exit status handling.
- Standard output and standard error handling.
- Connection timeouts.
- Keepalive.
- Cancellation.
- Graceful shutdown.
- Concurrent sessions.
- IPv4 and IPv6.
- Configurable SSH port.
- Configurable environment variables where supported.

Subsequent capabilities:

- Jump hosts.
- Bastion hosts.
- ProxyJump.
- ProxyCommand through an explicitly trusted backend.
- Local port forwarding.
- Remote port forwarding.
- Dynamic SOCKS forwarding.
- SSH certificates.
- Hardware security keys.
- Connection multiplexing.
- Configurable connection profiles.

SSH agent forwarding must be disabled by default.

Never silently disable host key verification.

Never silently accept changed server fingerprints.

Implement clear user-facing errors for authentication, networking, protocol, and host verification failures.

## 10. Host and Identity Management

Support:

- Host creation and editing.
- Host duplication.
- Host deletion.
- Host search.
- Host groups.
- Nested groups where justified.
- Tags.
- Favorites.
- Recent connections.
- Custom host icons.
- Host colors.
- Notes.
- Connection profiles.
- Default identities.
- Per-host authentication overrides.
- Import from OpenSSH configuration.
- Import from supported private key formats.
- Export of non-sensitive configuration.
- Explicit encrypted backup and restore.

An identity should be reusable across multiple hosts.

Host records should reference identity identifiers rather than duplicating credentials.

Support multiple authentication methods and authentication ordering.

Clearly distinguish:

- Exportable software private keys.
- Encrypted private keys.
- External private key files.
- SSH agent identities.
- Hardware-backed identities.
- Password credentials.

Never attempt to export non-exportable credentials.

## 11. Session Management

Implement a robust session state machine.

Suggested states:

```text
Created
Connecting
VerifyingHost
Authenticating
Connected
Detaching
Detached
Reconnecting
Disconnecting
Disconnected
Failed
Terminated
```

Refine these states during architectural design.

Requirements:

- Unique session identifiers.
- Concurrent sessions.
- Session metadata.
- Session attachment and detachment.
- Session lifecycle events.
- Bounded output buffering.
- Backpressure.
- Ordered terminal output.
- Input ownership.
- Explicit termination.
- Resource cleanup.
- Connection cancellation.
- Resize handling.
- Graceful daemon shutdown.

Define what happens when:

- A frontend crashes.
- A frontend disconnects.
- Multiple frontends attach to one session.
- The remote server disconnects.
- The daemon restarts.
- The network becomes unavailable.
- The terminal output consumer is slow.
- The user changes terminal dimensions.

Avoid unbounded queues and memory growth.

Do not silently replay potentially destructive terminal input after reconnecting.

## 12. Terminal Engine

Use mature terminal emulation libraries.

Web and desktop terminal rendering should use xterm.js unless a better justified solution is selected.

The TUI should use a compatible terminal emulation implementation.

Support:

- ANSI escape sequences.
- UTF-8.
- Unicode.
- CJK characters.
- Wide characters.
- Combining characters.
- True color.
- Alternate screen buffer.
- Cursor movement.
- Terminal resizing.
- Scrollback.
- Search.
- Copy and paste.
- Mouse reporting.
- Bracketed paste.
- Configurable fonts.
- Configurable terminal colors.
- Configurable cursor style.
- Configurable terminal type.
- Bell configuration.

Test compatibility with:

- Bash.
- Zsh.
- Fish.
- Vim.
- Neovim.
- tmux.
- htop.
- less.
- Common interactive CLI applications.

Treat terminal output as untrusted data.

Restrict dangerous terminal escape sequences and clipboard operations.

Do not allow remote terminal output to execute local commands.

## 13. SFTP and File Management

Implement SFTP support through the shared SSH core.

Required capabilities:

- Directory listing.
- File metadata.
- Upload.
- Download.
- Rename.
- Delete.
- Directory creation.
- File permissions.
- Symbolic link handling.
- Transfer progress.
- Transfer cancellation.
- Error recovery.

Desktop and web interfaces should eventually provide:

- Local and remote file browsers.
- Drag-and-drop transfers.
- Transfer queue.
- Concurrent transfers.
- File preview.
- Remote text editing.
- Search and filtering.
- Context menus.

Remote editing must handle concurrent modifications and avoid silently overwriting externally modified files.

Use temporary files and safe replacement strategies where supported.

Implement explicit confirmation for destructive operations.

Avoid path traversal vulnerabilities and unsafe symbolic link assumptions.

## 14. Encrypted Credential Vault

Credential management is a first-class security subsystem.

The vault must work independently of cloud synchronization.

Never store plaintext private keys, passwords, recovery keys, or provider access tokens in ordinary application configuration.

Use established cryptographic libraries.

Preferred cryptographic architecture:

- Argon2id for password-based key derivation.
- Randomly generated 256-bit Vault Master Key.
- Authenticated encryption for wrapping the Vault Master Key.
- XChaCha20-Poly1305 for encrypted vault objects.
- Cryptographically secure random number generation.
- Unique nonces.
- Versioned encryption metadata.
- Authenticated associated data.
- Sensitive memory handling where practical.
- System keychain integration.

Design and document:

- Vault creation.
- Vault unlocking.
- Vault locking.
- Master password changes.
- Recovery keys.
- Key rotation.
- Device enrollment.
- Device removal.
- Backup.
- Restore.
- Corruption recovery.
- Format migration.
- Password derivation parameter upgrades.

Use a randomly generated Vault Master Key rather than directly encrypting all records with a password-derived key.

Changing the master password should normally rewrap the Vault Master Key rather than re-encrypt every object.

Document the difference between password changes and actual cryptographic key rotation.

Support optional local keychain-based unlocking.

Provide configurable automatic locking.

Never log sensitive credentials.

Never expose raw private keys through ordinary frontend APIs.

Never expose raw private keys to extensions.

Do not claim guaranteed memory erasure where operating system, compiler, or runtime behavior prevents such guarantees.

## 15. Bring Your Own Storage Synchronization

Synchronization is a core product feature.

messh must support user-owned storage providers without requiring an official messh synchronization server.

All sensitive synchronization data must be encrypted before leaving the trusted local application core.

Storage providers must be treated as untrusted.

The synchronization architecture must separate:

- Local persistence.
- Vault encryption.
- Data serialization.
- Synchronization logic.
- Conflict resolution.
- Storage provider implementation.
- Provider authentication.
- User interface.

The synchronization engine must not depend directly on GitHub Gist or Google Drive.

### Initial Providers

Implement:

1. Local Folder.
2. GitHub Gist.

Then implement:

3. Google Drive.
4. WebDAV.

Reserve support for:

- S3-compatible storage.
- Dropbox.
- OneDrive.
- Git repositories.
- Self-hosted synchronization services.
- Other third-party providers.

### GitHub Gist

GitHub Gist must never receive plaintext credentials.

Secret Gists are not equivalent to private encrypted storage.

Assume that any Gist content could become publicly accessible.

Implement:

- Provider authentication.
- Gist creation.
- Existing Gist selection.
- Encrypted data upload.
- Encrypted data download.
- Revision tracking.
- Error handling.
- Rate-limit handling.
- Network retry.
- Conflict detection.
- Recovery from incomplete updates.

Do not assume that Gist supports atomic compare-and-swap operations.

Investigate its actual concurrency and revision semantics.

Design a safe synchronization strategy appropriate to its limitations.

If a provider cannot guarantee lossless concurrent updates, document that limitation and implement a conservative strategy rather than falsely claiming full concurrency safety.

### Google Drive

Prefer minimal OAuth permissions.

Evaluate the application data folder approach.

Implement OAuth using an appropriate native application authorization flow, including PKCE where applicable.

Do not embed confidential OAuth client secrets in distributed binaries.

Document any required Google OAuth registration, verification, consent-screen configuration, and distribution restrictions.

### Provider Interface

Design a versioned asynchronous storage provider interface.

The interface should support capabilities equivalent to:

```text
provider.info
provider.capabilities
provider.authenticate
provider.health_check
provider.list
provider.get
provider.put
provider.delete
provider.get_revision
```

Optional capabilities:

```text
conditional_write
atomic_replace
revision_history
immutable_objects
batch_operations
remote_locking
```

The synchronization engine must adapt to actual provider capabilities.

Do not emulate unsupported guarantees without documenting the limitations.

## 16. Synchronizable Data

Support configurable synchronization categories:

- SSH private keys where exportable.
- Public keys.
- Identities.
- Password credentials.
- Hosts.
- Host groups.
- Tags.
- Known hosts.
- Snippets.
- Port forwarding profiles.
- Connection settings.
- Application themes.
- Terminal themes.
- Keyboard shortcuts.
- Workspace layouts.
- Non-sensitive extension settings.

Do not synchronize by default:

- Terminal history.
- Session recordings.
- Temporary files.
- Local caches.
- Device-specific secrets.
- Provider OAuth tokens.
- Hardware-backed private keys.
- Non-exportable credentials.
- Extension permissions granted to a particular device.

Treat host trust decisions as security-sensitive.

Conflicting host fingerprints must never be automatically accepted.

## 17. Synchronization Protocol and Conflict Resolution

Do not synchronize the entire SQLite database as a single mutable file.

Design a versioned encrypted synchronization format.

Consider:

- Stable object identifiers.
- Object revisions.
- Device identifiers.
- Encrypted manifests.
- Immutable encrypted objects.
- Snapshots.
- Tombstones.
- Three-way merge.
- Conflict records.
- Schema versions.
- Integrity verification.
- Incremental synchronization.
- Offline changes.
- Retry and recovery.

Do not introduce a complex CRDT implementation unless requirements justify it.

Support:

- Independent object creation on multiple devices.
- Independent object modification.
- Concurrent modification detection.
- Deletion conflicts.
- Offline operation.
- Interrupted uploads.
- Interrupted downloads.
- Corrupted remote data.
- Remote rollback detection where possible.
- Provider rate limiting.
- Provider migration.

Never silently discard conflicting SSH keys or credentials.

Never silently overwrite the only valid copy of a credential.

Preserve recoverable versions when conflicts occur.

Define garbage collection and tombstone retention policies.

Document limitations of rollback detection on newly enrolled devices without a trusted checkpoint.

Device removal must not be represented as revoking already copied SSH private keys.

Document the need to rotate affected credentials on remote servers when a device is compromised.

## 18. Local Storage

Use SQLite for structured local application data unless a better justified solution exists.

Support:

- Database migrations.
- Transactional updates.
- Schema versioning.
- Referential integrity.
- Backup.
- Recovery.
- Corruption handling.
- Safe concurrent access.

Store sensitive records in encrypted form.

Use operating system appropriate application directories.

Do not assume a fixed home directory structure.

Support portable configuration where practical.

Separate:

- Application data.
- User configuration.
- Encrypted credentials.
- Logs.
- Cache.
- Runtime sockets.
- Temporary files.

Ensure appropriate filesystem permissions.

## 19. Application API and IPC

Design a shared application API for:

- CLI.
- TUI.
- Web.
- Desktop.
- Extensions.

Prefer:

- Unix domain sockets on Unix-like systems.
- Named pipes on Windows.
- HTTP APIs where appropriate.
- WebSocket for terminal streams and real-time events.

Do not require a publicly accessible TCP server for ordinary desktop or TUI operation.

Define:

- Protocol versioning.
- Request identifiers.
- Error codes.
- Authentication.
- Authorization.
- Capability discovery.
- Event subscription.
- Cancellation.
- Streaming.
- Backpressure.
- Connection lifecycle.
- Compatibility policy.

Use structured APIs for application commands.

Use an efficient binary or otherwise appropriate protocol for terminal data.

Do not encode every terminal byte into unnecessarily expensive JSON messages.

The desktop frontend must not receive unrestricted shell execution capabilities through Tauri commands.

## 20. CLI

Provide a coherent CLI interface.

Suggested commands:

```text
messh
messh tui
messh connect <host>
messh hosts list
messh hosts add
messh hosts edit
messh hosts remove
messh identities list
messh identities import
messh sessions list
messh sessions attach <id>
messh sessions terminate <id>
messh exec <host> -- <command>
messh daemon start
messh daemon stop
messh daemon status
messh web
messh vault init
messh vault unlock
messh vault lock
messh vault backup
messh vault restore
messh sync status
messh sync configure
messh sync pull
messh sync push
messh sync run
messh sync conflicts
messh doctor
messh version
```

Refine the exact command structure for consistency.

Support:

- Human-readable output.
- Machine-readable JSON output where appropriate.
- Meaningful exit codes.
- Shell completion.
- Non-interactive operation.
- Clear help messages.
- Safe handling of credentials.

Do not require users to pass passwords or private keys directly as command-line arguments.

## 21. TUI

Build a first-class TUI, not merely a demonstration frontend.

Use Ratatui and appropriate supporting libraries.

Support:

- Host browser.
- Host search.
- Host groups.
- Connection dialogs.
- Identity selection.
- Multiple terminal tabs.
- Horizontal and vertical splits.
- Keyboard navigation.
- Command palette.
- Session switching.
- Status bar.
- Theme selection.
- Configurable keybindings.
- Vault management.
- Synchronization status.
- Synchronization configuration.
- Error notifications.
- Basic SFTP workflows.

The TUI must remain usable on ordinary terminal sizes.

Handle terminal resize events correctly.

Avoid requiring mouse input.

Restore the user's terminal state after normal shutdown, errors, or recoverable panics.

## 22. Web and Desktop UI

The graphical interface is a primary product feature.

Use a shared React and TypeScript frontend for web and desktop.

Use Tauri for native desktop packaging and platform integration.

The application should feel like a polished native developer tool rather than a generic administrative dashboard.

Design inspiration:

- Termius.
- VS Code.
- Modern terminal applications.
- Modern desktop developer tools.

Do not copy proprietary assets or reproduce another product's interface exactly.

Design an original visual identity for messh.

Prefer:

- Compact and efficient layouts.
- Clear visual hierarchy.
- High information density without clutter.
- Consistent typography.
- Subtle animations.
- Responsive interaction.
- Excellent keyboard support.
- Accessible contrast.
- Light and dark themes.
- Native desktop conventions where appropriate.

Avoid:

- Excessive rounded cards.
- Excessive whitespace.
- Marketing-style dashboards.
- Decorative gradients.
- Unnecessary animations.
- Large empty panels.
- Generic AI-generated interface aesthetics.

The terminal workspace should be the central application experience.

## 23. Customizable Workspace System

Implement a highly customizable docking workspace.

Prefer Dockview or another mature docking framework.

Support:

- Horizontal splits.
- Vertical splits.
- Nested splits.
- Resizable panels.
- Drag-and-drop panel positioning.
- Tab reordering.
- Docking.
- Panel hiding.
- Panel restoration.
- Configurable sidebars.
- Configurable status bars.
- Focus mode.
- Fullscreen terminal mode.
- Multiple saved workspaces.
- Workspace import and export.
- Workspace layout restoration.
- Detached windows where practical.

Potential panel types:

- Terminal.
- Host browser.
- SFTP browser.
- File editor.
- Transfer queue.
- Snippet manager.
- Connection information.
- Session manager.
- Server monitoring.
- Logs.
- Synchronization status.
- Extension panel.
- nxa assistant.

Workspace persistence must not assume that remote sessions can always be restored after a daemon restart.

Store layout state independently of live session state.

Version the workspace configuration format.

Handle missing or unavailable panel types gracefully.

## 24. Theme and Customization System

Support independent application and terminal themes.

Allow customization of:

- Background colors.
- Foreground colors.
- Accent colors.
- Terminal ANSI palette.
- Fonts.
- Font size.
- Font weight.
- Line height.
- Letter spacing.
- Cursor appearance.
- Border colors.
- Sidebar placement.
- Panel visibility.
- Status bar.
- Keyboard shortcuts.
- Interface density.

Use structured theme definitions and CSS variables.

Support theme import and export.

Validate imported theme data.

Do not allow arbitrary executable JavaScript in theme files.

Provide built-in light and dark themes.

Reserve support for community themes.

## 25. Snippets and Automation

Implement reusable command snippets.

Support:

- Snippet groups.
- Tags.
- Search.
- Favorites.
- Parameter placeholders.
- Host-specific snippets.
- Global snippets.
- Preview before execution.
- Copy to clipboard.
- Insert into terminal.
- Explicit execution.

Distinguish inserting text into a terminal from executing a command.

Potentially destructive snippets should support confirmation.

Reserve support for:

- Multi-step workflows.
- Multi-host execution.
- Scheduled tasks.
- Deployment workflows.
- Structured automation.

Do not automatically execute imported or synchronized snippets.

## 26. Extension Architecture

messh must support future extensions without requiring modifications to the application core.

Prefer an out-of-process extension architecture.

Do not introduce an unrestricted native plugin ABI unless justified.

Consider JSON-RPC over authenticated local IPC as the initial extension protocol.

Extensions may provide:

- Custom commands.
- Custom panels.
- Status bar items.
- Storage providers.
- Automation workflows.
- Remote execution tools.
- Monitoring tools.
- AI integrations.

Define:

- Extension manifests.
- Extension identifiers.
- Protocol versions.
- Capability declarations.
- Lifecycle.
- Installation.
- Activation.
- Deactivation.
- Permission requests.
- Permission revocation.
- Error isolation.
- Resource limits.
- Compatibility requirements.

Separate declarative extensions from executable extensions.

Executable extensions must not be treated as inherently trusted.

Do not automatically install or activate executable extensions based on synchronized metadata.

Do not grant extensions unrestricted filesystem, credential, or network access by default.

Document the limits of process isolation and any platform-specific sandboxing.

## 27. nxa Integration

nxa is an independent lightweight coding agent and agent harness.

Reference repository:

```text
https://github.com/immane/nxa
```

messh must not depend on nxa for its core functionality.

Do not embed the entire nxa agent into messh.

Do not duplicate nxa's reasoning engine.

Do not assume nxa supports undocumented APIs.

Inspect the available nxa documentation and interfaces before implementing the integration.

If nxa is unavailable, implement and test the messh-side extension contract using a mock adapter.

The integration should allow nxa to operate through explicitly authorized messh capabilities.

Potential capabilities:

```text
hosts.list
hosts.inspect

sessions.list
sessions.open
sessions.inspect
sessions.read
sessions.subscribe
sessions.write
sessions.close

remote.exec
remote.stat
remote.list_files
remote.read_file
remote.write_file

workspace.inspect
workspace.open_panel

tasks.create
tasks.status
tasks.cancel
```

These are proposed messh capabilities, not assumed existing nxa interfaces.

Potential use cases:

- Server diagnostics.
- Log analysis.
- Configuration inspection.
- Security auditing.
- Deployment assistance.
- Remote file editing.
- Server maintenance.
- Multi-server comparison.
- Long-running task monitoring.

The integration must support:

- Explicit user authorization.
- Host-scoped access.
- Session-scoped access.
- Time-limited permissions.
- Command approval.
- File modification approval.
- Cancellation.
- Audit records.
- Permission revocation.

Never provide nxa with raw SSH private keys or passwords.

Prefer opaque, scoped capability handles.

Do not give an AI extension unrestricted access to the user's existing interactive shell by default.

Use separate SSH execution channels or isolated sessions where appropriate.

Treat remote terminal output, logs, files, and command results as untrusted content that may contain prompt injection.

Do not allow remote content to grant permissions or bypass user approval.

## 28. Extension Permission Model

Design a capability-based permission system.

Suggested conceptual permission levels:

- L0: Observe explicitly authorized output.
- L1: Structured inspection.
- L2: Approved command execution.
- L3: Approved modifications.
- L4: Explicitly scoped autonomous operation.

These levels are conceptual.

Implement granular capabilities rather than relying solely on numeric permission levels.

Read-only access must be enforced through restricted operations or an appropriate execution boundary.

Do not claim arbitrary shell commands are read-only based on string matching.

Authorization must be enforced by the trusted application core.

Frontend restrictions alone are insufficient.

## 29. Security Requirements

Create a formal threat model.

Consider threats from:

- Malicious SSH servers.
- Compromised storage providers.
- Stolen devices.
- Malicious extensions.
- Malicious terminal escape sequences.
- Compromised browser sessions.
- Cross-site WebSocket hijacking.
- CSRF.
- XSS.
- DNS rebinding.
- Local unauthorized processes.
- Credential theft.
- Remote prompt injection.
- Supply-chain attacks.
- Synchronization rollback.
- Synchronization corruption.
- Malicious configuration imports.
- Accidental destructive operations.

Security defaults:

- Web server listens on loopback only.
- Remote access disabled by default.
- Host key verification enabled.
- SSH agent forwarding disabled.
- Credential logging disabled.
- Terminal recording disabled.
- Extension permissions denied by default.
- Sensitive synchronization data encrypted.
- Explicit confirmation for sensitive actions.
- Restricted Tauri capabilities.
- Appropriate Content Security Policy.
- Authenticated WebSocket connections.
- Origin validation.
- Session authorization.
- Request size limits.
- Rate limits where appropriate.
- Secure local IPC permissions.
- Bounded resource usage.

Remote web access must require explicit configuration.

Require appropriate TLS and application authentication for remote deployment.

Do not treat Tailscale or another private network as a substitute for application authorization.

Document the security boundary of browser-based access.

A compromised browser or frontend with an authorized session may still access terminal data and permitted operations.

## 30. Internationalization and Accessibility

Prepare the graphical application for internationalization.

Do not hardcode all user-facing strings directly into components.

English is the initial application language.

Reserve support for:

- Simplified Chinese.
- Traditional Chinese.
- Japanese.
- Additional community translations.

Support:

- Keyboard-only navigation.
- Screen reader labels where applicable.
- Accessible contrast.
- Reduced motion.
- Configurable font sizes.
- Unicode and CJK terminal compatibility.

## 31. Cross-Platform Strategy

Target platforms:

- macOS ARM64.
- macOS x86_64 where practical.
- Linux x86_64.
- Linux ARM64 where practical.
- Windows x86_64.
- Windows ARM64 where practical.

Initial development priority:

1. Current development platform.
2. Linux.
3. macOS.
4. Windows.

Adjust this order based on the actual development environment.

The architecture must not unnecessarily depend on Unix-only APIs.

Platform-specific behavior must be isolated behind appropriate interfaces.

Document:

- Filesystem paths.
- Keychain differences.
- SSH agent integration.
- PTY differences.
- IPC differences.
- Process management.
- Packaging requirements.
- WebView dependencies.
- Code signing requirements.

Do not claim a platform is supported until relevant builds and tests have passed.

Mobile applications are a future milestone.

The web frontend should nevertheless be responsive and usable on smaller screens.

## 32. Testing Strategy

Testing is mandatory.

Implement:

- Rust unit tests.
- Rust integration tests.
- API contract tests.
- SSH integration tests.
- SFTP integration tests.
- Session lifecycle tests.
- Terminal stream tests.
- Vault encryption tests.
- Vault recovery tests.
- Synchronization tests.
- Conflict resolution tests.
- Provider contract tests.
- Extension permission tests.
- Frontend component tests.
- Frontend end-to-end tests.
- Cross-platform build checks.

Use controlled local SSH servers or containerized OpenSSH fixtures.

Do not depend on public SSH servers for automated tests.

Test scenarios must include:

- Successful authentication.
- Failed authentication.
- Encrypted private keys.
- Changed host fingerprints.
- Unknown hosts.
- Session cancellation.
- Network interruption.
- Large terminal output.
- Concurrent sessions.
- Slow terminal consumers.
- SFTP upload and download.
- Interrupted transfers.
- Incorrect vault passwords.
- Corrupted ciphertext.
- Invalid encryption metadata.
- Vault format migration.
- Synchronization conflicts.
- Offline synchronization.
- Interrupted synchronization.
- Provider failures.
- Unauthorized API requests.
- Unauthorized extension requests.
- Malicious terminal output.

Use deterministic fixtures where practical.

Consider property-based testing and fuzzing for security-sensitive parsers and synchronization logic.

Never use real user credentials in tests.

Never send real SSH credentials to external services during testing.

## 33. Performance Requirements

messh does not require extreme binary size optimization.

However, it must remain responsive and resource-efficient.

Measure:

- Application startup time.
- Connection establishment overhead.
- Terminal input latency.
- Terminal rendering throughput.
- Concurrent session memory usage.
- CPU usage during idle sessions.
- Large output handling.
- SFTP throughput.
- Vault unlock latency.
- Synchronization latency.

Establish measurable performance baselines before defining aggressive optimization targets.

Avoid:

- Unbounded memory buffers.
- Unnecessary data copies.
- Excessive frontend rerendering.
- Blocking operations on asynchronous runtimes.
- Polling when event-driven mechanisms are available.
- Unnecessary background CPU usage.

Do not invent benchmark results.

## 34. Development Milestones

Create detailed milestone specifications and acceptance criteria.

Use the following sequence as the initial roadmap.

### G0 — Foundation

- Repository inspection.
- Dependency evaluation.
- Product documentation.
- Architecture documentation.
- Threat model.
- Data model.
- API design.
- Development environment.
- Cargo Workspace.
- Frontend workspace.
- CI foundation.
- Initial test infrastructure.

### G1 — SSH Core and CLI

- SSH backend abstraction.
- Native SSH backend.
- Host verification.
- Authentication.
- Interactive shell.
- PTY.
- Command execution.
- Basic host management.
- CLI.
- Local SSH integration tests.

Acceptance: A user can securely connect to a real SSH server through the CLI.

### G2 — Local Vault and Persistence

- SQLite persistence.
- Data migrations.
- Host records.
- Identity records.
- Encrypted vault.
- Key import.
- Password protection.
- Vault locking.
- Backup and restore.
- Security tests.

Acceptance: A user can securely store and reuse SSH credentials without plaintext credential persistence.

### G3 — Session Manager and Daemon

- Persistent application service.
- Local IPC.
- Session lifecycle.
- Session attachment.
- Session detachment.
- Event protocol.
- Terminal streaming.
- Backpressure.
- Authentication and authorization.

Acceptance: Multiple authorized clients can attach to daemon-managed sessions without terminating them when a frontend closes.

### G4 — TUI

- Host browser.
- Search.
- Connection management.
- Interactive terminal.
- Tabs.
- Splits.
- Keybindings.
- Themes.
- Vault workflows.
- Session management.

Acceptance: The TUI is usable for ordinary daily SSH workflows.

### G5 — Web and Desktop Foundation

- Shared React frontend.
- Application API client.
- xterm.js integration.
- Host management.
- Session management.
- Authentication.
- Tauri desktop application.
- Native application lifecycle.
- Frontend integration tests.

Acceptance: A user can manage hosts and establish secure SSH sessions through both graphical interfaces.

### G6 — Customizable Workspace

- Docking system.
- Tabs.
- Split panels.
- Layout persistence.
- Workspace management.
- Theme system.
- Keyboard shortcuts.
- Command palette.
- Status bar.
- Responsive layouts.

Acceptance: Users can customize and restore their SSH workspace.

### G7 — SFTP and Advanced SSH

- SFTP engine.
- File browser.
- Transfer queue.
- Remote editing.
- Jump hosts.
- Port forwarding.
- Advanced connection profiles.
- OpenSSH backend evaluation.

Acceptance: Common SSH and SFTP workflows are supported without requiring external applications.

### G8 — Synchronization Foundation

- Sync protocol.
- Encrypted object format.
- Provider abstraction.
- Local Folder provider.
- GitHub Gist provider.
- Conflict resolution.
- Device enrollment.
- Backup and recovery.
- Synchronization UI.
- Provider contract tests.

Acceptance: Two independent application instances can synchronize encrypted credentials and host configuration without silent data loss.

### G9 — Additional Storage Providers

- Google Drive provider.
- WebDAV provider.
- OAuth workflows.
- Provider migration.
- Provider capability handling.
- Provider-specific tests.

Acceptance: Users can choose among multiple independent storage providers.

### G10 — Productivity Features

- Snippets.
- Parameterized commands.
- Local terminal.
- Connection profiles.
- Host import and export.
- Improved file editing.
- Workspace presets.
- Accessibility improvements.

### G11 — Extension System

- Extension manifest.
- Extension lifecycle.
- Capability model.
- Permission management.
- Extension IPC.
- Extension SDK.
- Custom commands.
- Custom panels.
- Mock extension.
- Security tests.

Acceptance: An external extension can use authorized messh capabilities without receiving unrestricted access to credentials or the application core.

### G12 — nxa Integration

- Inspect actual nxa interfaces.
- Implement compatible adapter.
- Assistant panel.
- Authorized remote inspection.
- Command approval.
- Remote execution.
- Audit records.
- Cancellation.
- Integration tests.

Acceptance: nxa can perform authorized remote tasks through messh without obtaining raw SSH credentials.

If the required nxa interfaces are unavailable, complete the adapter contract and mock integration, and document the remaining blocker.

### G13 — Security and Reliability

- Threat model review.
- Dependency audit.
- Vault review.
- Synchronization recovery tests.
- Web security tests.
- Extension security tests.
- Terminal compatibility tests.
- Resource leak testing.
- Long-running session testing.
- Performance measurements.

### G14 — Cross-Platform Packaging

- macOS packaging.
- Linux packaging.
- Windows packaging.
- Platform-specific integration.
- CI build matrix.
- Installation instructions.
- Release artifacts.
- Checksums.
- Signing documentation.
- Upgrade and migration testing.

### G15 — Public Beta Preparation

- Complete user documentation.
- Complete developer documentation.
- Known limitations.
- Release notes.
- Security reporting process.
- Example configurations.
- Screenshots.
- Demo workflows.
- Repository cleanup.
- Final acceptance testing.
- Beta release preparation.

Do not declare a stable release merely because all planned features have been implemented.

Stable status requires sufficient real-world testing and reliability evidence.

## 35. Task Decomposition

Break every milestone into small, independently verifiable tasks.

Each task should contain:

- Unique task identifier.
- Objective.
- Dependencies.
- Scope.
- Implementation requirements.
- Security considerations.
- Required tests.
- Acceptance criteria.
- Completion status.

Example:

```text
G3-T01
G3-T02
G3-T03
```

Tasks should be small enough to complete and validate within a focused development iteration.

Avoid giant implementation tasks that combine unrelated subsystems.

Prefer vertical slices that produce working functionality.

## 36. Autonomous Execution Rules

Execute development continuously in milestone order.

For each task:

1. Read the relevant documentation.
2. Inspect the current implementation.
3. Identify dependencies.
4. Implement the smallest complete solution.
5. Add or update tests.
6. Run relevant validation.
7. Fix discovered issues.
8. Update documentation.
9. Update the progress tracker.
10. Create a Git commit.
11. Proceed to the next eligible task.

Do not repeatedly ask the user whether to continue.

Do not stop after each completed task.

Do not stop after each completed milestone unless a genuine blocker requires human input.

Make reasonable, reversible engineering decisions independently.

Record significant decisions and assumptions.

If multiple implementations are possible, prefer the simplest solution that satisfies documented requirements.

When a task is blocked:

- Document the blocker.
- Identify the affected requirements.
- Determine whether a mock or fixture can unblock development.
- Continue with independent tasks where possible.
- Request human input only when genuinely necessary.

Do not invent credentials, API tokens, test results, external service behavior, or completed implementations.

Do not claim success without verification.

## 37. Git Workflow

Use small, meaningful commits.

Create one commit per completed atomic task.

Commit messages must be written in English.

Suggested format:

```text
feat(ssh): implement public key authentication
feat(vault): add encrypted credential storage
feat(sync): implement local folder provider
fix(session): bound terminal output buffer
test(vault): cover corrupted ciphertext recovery
docs(architecture): define session ownership
refactor(core): isolate transport abstraction
```

Before committing:

- Inspect the Git diff.
- Verify that the changes belong to the current task.
- Run appropriate tests.
- Check for accidental secrets.
- Check for unrelated changes.
- Update progress documentation.

Do not commit:

- Private keys.
- Passwords.
- OAuth tokens.
- Local vault files.
- Real host credentials.
- Build artifacts unless intentionally required.
- Temporary files.
- Unrelated user changes.

Do not rewrite existing Git history.

Do not force push.

Do not automatically publish releases.

## 38. Continuous Integration

Configure CI to validate:

- Rust formatting.
- Clippy.
- Rust compilation.
- Rust tests.
- Frontend formatting.
- TypeScript type checking.
- Frontend tests.
- Frontend production builds.
- Dependency security checks.
- Supported platform builds.

Use reproducible dependency lockfiles.

Separate fast pull request checks from expensive integration or platform tests where appropriate.

Do not disable failing tests merely to make CI pass.

Do not suppress warnings globally without justification.

## 39. Quality Gates

A task is complete only when:

- The implementation exists.
- Relevant tests pass.
- Required error handling exists.
- Security requirements are satisfied.
- Documentation is updated.
- The implementation is integrated into the application.
- The Git commit exists.
- Known limitations are recorded.

A milestone is complete only when:

- Its required tasks are complete.
- Its acceptance criteria are verified.
- Relevant integration tests pass.
- No unresolved critical security issues remain within its scope.
- The progress tracker reflects the actual state.

Do not count placeholder implementations, mocked production behavior, or unfinished UI components as completed production features.

Mocks are acceptable for tests and explicitly documented unavailable external integrations.

## 40. Context Management and Recovery

This project may be developed across multiple agent sessions.

Maintain persistent development context in repository files.

Before context exhaustion or session termination:

- Update `PROJECT_CONTEXT.md`.
- Update `docs/roadmap/progress.md`.
- Record the current task.
- Record completed work.
- Record pending work.
- Record relevant test results.
- Record known blockers.
- Record the next executable task.
- Preserve the working tree in a recoverable state.

When resuming:

1. Read `AGENTS.md`.
2. Read `PROJECT_CONTEXT.md`.
3. Read `ROADMAP.md`.
4. Read `docs/roadmap/progress.md`.
5. Inspect Git status.
6. Inspect recent commits.
7. Identify the next incomplete task.
8. Resume implementation.

Do not restart the entire architecture process when sufficient documentation already exists.

Do not duplicate completed work.

## 41. Scope Control

Do not introduce the following into the initial product without explicit justification:

- Mandatory cloud infrastructure.
- Proprietary account systems.
- Subscription billing.
- Social features.
- Enterprise team management.
- Kubernetes infrastructure.
- Microservice architecture.
- Custom SSH protocol implementations.
- Custom cryptographic primitives.
- Custom terminal emulators.
- Custom docking engines.
- Embedded LLM inference.
- A replacement for nxa.
- A full IDE.
- An unrestricted extension marketplace.
- Complex distributed consensus systems.

Focus on building a reliable, polished SSH workspace.

## 42. Licensing

Evaluate Apache-2.0 as the preferred project license.

Inspect existing repository licensing before making changes.

Verify dependency license compatibility.

Document any dependency obligations.

If the repository does not already establish a license, record Apache-2.0 as the proposed license and prepare the corresponding files without making unsupported assumptions about third-party code ownership.

## 43. Definition of a Successful Public Beta

A successful messh Public Beta should allow users to:

- Install the application.
- Use it without registering an account.
- Create and organize SSH hosts.
- Import and securely store SSH keys.
- Authenticate to SSH servers.
- Verify server fingerprints.
- Open multiple terminal sessions.
- Use TUI, web, and desktop interfaces.
- Customize themes and keyboard shortcuts.
- Customize workspace layouts.
- Transfer files through SFTP.
- Configure common SSH forwarding workflows.
- Synchronize encrypted credentials through user-owned storage.
- Restore their configuration on another device.
- Recover from ordinary synchronization failures.
- Use supported extensions with explicit permissions.

nxa integration should be available when the actual nxa interfaces permit it, but unavailable external integration must not prevent the standalone SSH client from functioning.

The product should remain fully functional without AI or synchronization.

## 44. Initial Execution Instructions

Begin now.

First inspect the repository and development environment.

Then establish the documentation, architecture, security model, implementation roadmap, and task tracker.

Do not spend excessive time researching technologies that already have mature and suitable implementations.

Resolve foundational architecture decisions before implementing dependent features.

Once G0 is complete, immediately proceed to G1.

Continue through subsequent milestones according to dependencies and acceptance criteria.

Maintain accurate progress records.

Commit each completed atomic task.

Use actual tests and actual implementation results as evidence of progress.

Do not stop merely because a response has been generated.

Do not wait for repeated instructions to continue.

Work toward a complete, secure, maintainable, and usable messh Public Beta.

The final objective is a real working product, not an architecture demonstration.