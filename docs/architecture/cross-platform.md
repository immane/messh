# Cross-Platform Strategy

## 1. Target Platforms

| Priority | Platform | Target | Support status |
| --- | --- | --- | --- |
| 1 | Current development platform | macOS ARM64 (observed environment: macOS ARM64, Node 22, pnpm 10, no Rust installed initially) | Primary; not yet built tested |
| 2 | Linux | x86_64 | Primary CI target once toolchain exists |
| 2 | Linux | ARM64 | Best-effort until CI passes |
| 3 | macOS | x86_64 | Best-effort where practical |
| 3 | Windows | x86_64 | Primary CI target once toolchain exists |
| 3 | Windows | ARM64 | Best-effort where practical |

Do not claim a platform is supported until relevant builds and tests pass in CI. Mobile is out of
scope for Public Beta; the web frontend must remain responsive on small screens.

Platform-specific code is isolated behind interfaces in the core/vault/server crates; no
unnecessary Unix-only APIs in shared logic.

## 2. Filesystem Paths

Resolved by `messh-core` paths using OS-conventional directories (see
[../specifications/configuration.md](../specifications/configuration.md)):

| Purpose | macOS | Linux | Windows |
| --- | --- | --- | --- |
| Config | `~/Library/Application Support/dev.messh.messh/config.toml` | `$XDG_CONFIG_HOME/messh/config.toml` (`~/.config/messh`) | `%APPDATA%\messh\messh\config.toml` |
| Data (db, vault) | `~/Library/Application Support/dev.messh.messh/` | `$XDG_DATA_HOME/messh/` (`~/.local/share/messh`) | `%LOCALAPPDATA%\messh\messh\` |
| Cache | `~/Library/Caches/dev.messh.messh/` | `$XDG_CACHE_HOME/messh/` | `%LOCALAPPDATA%\messh\messh\cache\` |
| Logs | `~/Library/Logs/dev.messh.messh/` | `$XDG_STATE_HOME/messh/logs/` | `%LOCALAPPDATA%\messh\messh\logs\` |
| Runtime (sockets) | `$TMPDIR/messh-<uid>/` (0700) | `$XDG_RUNTIME_DIR/messh/` | Named pipe `\\.\pipe\messh-daemon-v1` |
| Temp | OS temp | OS temp / `$XDG_RUNTIME_DIR` | OS temp |

- Do not assume a fixed home directory layout; honor environment overrides and portable mode via
  `MESSH_HOME`.
- Directory creation checks permissions and symlink safety. On Unix, files containing secrets are
  created with 0600 and directories 0700.
- Long path and non-ASCII username/path handling is tested on Windows.

## 3. Keychain Differences

- macOS: Keychain Services (login keychain).
- Windows: Credential Manager (Windows Credential Store).
- Linux: Secret Service (D-Bus) when a keyring daemon is available; headless Linux may lack it.
- Fallback: password unlock always available; keychain failures never block vault access or delete
  data. The keychain integration is isolated behind a trait with per-platform implementations and
  tests using fake backends in CI and manual checks on real platforms.

## 4. SSH Agent Integration

- Unix: `SSH_AUTH_SOCK` (and standard agent socket path); agent identity listing/signing.
- Windows: OpenSSH Authentication Agent named pipe (`\\.\pipe\openssh-ssh-agent`) where available;
  Pageant compatibility only if a maintained library/interface is justified and documented.
- Agent forwarding is disabled by default on all platforms; opt-in requires explicit host setting
  and warning.
- Agent unavailable errors are typed and actionable.

## 5. PTY and Terminal Differences

- Local terminal (G10) uses `portable-pty` or equivalent: Unix PTYs vs Windows ConPTY. Terminal
  emulation is provided by xterm.js (frontend) and the TUI emulator, not OS-specific code.
- Remote PTY behavior comes from the SSH server; terminal type defaults to `xterm-256color`.
- Windows console input/encoding specifics (UTF-8, IME) are handled in the TUI/frontend layers and
  tested with CJK input where possible.
- Shell defaults for the local terminal (for example `$SHELL`, `COMSPEC`/PowerShell) are
  configurable and never hardcoded to `/bin/sh`.

## 6. IPC and Process Management

- Unix: Unix domain sockets with 0700 directory/0600 socket and peer UID verification where
  available. Signals (SIGINT/SIGTERM/SIGHUP) handled; daemon detached from terminal session.
- Windows: Named pipes with user-only security descriptor; console control events / service stop
  handled; no Unix signal assumptions.
- Daemonization differs: on Windows a background process is started with appropriate flags; on
  Unix double-fork or service-manager integration; desktop shell may spawn and monitor the daemon.
- Single-instance locking uses platform file locking (advisory lock/`LockFileEx`) behind an
  abstraction; stale lock handling is careful not to unlock an active daemon.

## 7. WebView and Desktop Packaging Requirements

- macOS: WKWebView (system); app bundle, hardened runtime, code signing and notarization
  documentation for releases (signing material not committed).
- Windows: WebView2 (may require Evergreen runtime or bootstrapper documentation); MSI/NSIS
  packaging per chosen Tauri bundler; code signing documentation.
- Linux: WebKitGTK (package names documented per distro family), AppImage/deb/rpm options chosen
  during G14; sandbox/namespace requirements documented.
- Tauri 2 capabilities minimized across platforms; no shell plugin.

## 8. Platform-Specific Behavior Isolation

- `cfg`-gated modules are small and behind traits: paths, keychain, agent, IPC transport, process
  locking, suspend detection, platform open-URL/file dialogs.
- Core domain logic is platform-neutral and unit-tested on all CI targets.
- Avoid `#[cfg(unix)]` leaking into session/vault/sync logic; use abstract interfaces.
- Native dependencies (OpenSSL vs rustls, SQLite bundling, WebKitGTK) are selected per platform and
  documented; rustls is preferred where it avoids system TLS dependencies, with provider HTTPS
  compatibility verified.

## 9. CI Build Matrix

- Fast PR checks: formatting, clippy, unit tests, frontend lint/typecheck/tests/build on Linux
  (plus current dev platform where available).
- Platform matrix: macOS ARM64, Linux x86_64, Windows x86_64 builds and tests; additional targets
  best-effort.
- Integration tests requiring OpenSSH server run on Linux containers or local fixtures; Windows/macOS
  run unit/contract tests and fixture-based tests where feasible.
- Packaging artifacts produced in release workflow with checksums and platform signing
  documentation; CI never holds long-lived unpublished signing secrets without repository
  configuration.

## 10. Platform Support Claims and Documentation

- `docs/roadmap/progress.md` records which platforms actually built and passed tests.
- Installation instructions in [../development/setup.md](../development/setup.md) and release
  notes list tested versions.
- Known platform limitations (for example Linux keychain availability, WebKitGTK dependency,
  Windows agent support, ARM64 testing gaps) are recorded in
  [../roadmap/known-limitations.md](../roadmap/known-limitations.md).
- A platform is never advertised as supported solely because code compiles for its target triple.
