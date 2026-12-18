# Feature Matrix

Status values: **Planned** (specified, not implemented), **In progress**, **Implemented**,
**Deferred** (reserved beyond Public Beta). The repository currently implements no product
features; every feature below is **Planned** unless [../roadmap/progress.md](../roadmap/progress.md)
states otherwise.

Surface legend: **C** = core service, **CLI** = command line, **TUI** = terminal UI,
**Web** = browser UI, **Desktop** = Tauri desktop UI.

## Host and Identity Management

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Host CRUD and duplicate | G1/G2 | ● | ● | ● | ● | ● | Planned |
| Host search, groups, tags, favorites | G1/G2 | ● | ● | ● | ● | ● | Planned |
| Recent connections, icon, color, notes | G2 | ● | ○ | ● | ● | ● | Planned |
| Connection profiles and auth overrides | G1/G7 | ● | ● | ● | ● | ● | Planned |
| Identity CRUD and host references | G2 | ● | ● | ● | ● | ● | Planned |
| Password / private key / passphrase / agent / keyboard-interactive auth | G1 | ● | ● | ● | ● | ● | Planned |
| OpenSSH config import | G10 | ● | ● | ● | ● | ● | Planned |
| Key format import (OpenSSH, PEM where supported) | G2/G10 | ● | ● | ● | ● | ● | Planned |
| Non-sensitive config export | G10 | ● | ● | ● | ● | ● | Planned |
| Multiple auth methods with ordering | G1/G7 | ● | ● | ● | ● | ● | Planned |

## SSH and Sessions

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Native russh backend | G1 | ● | ● | ● | ● | ● | Planned |
| System OpenSSH backend interface | G1 (interface) / G7 (evaluation) | ● | ○ | ○ | ○ | ○ | Planned |
| Host key verification and known hosts | G1 | ● | ● | ● | ● | ● | Planned |
| Interactive shell, PTY, resize | G1 | ● | ● | ● | ● | ● | Planned |
| Non-interactive exec with exit status/stdout/stderr | G1 | ● | ● | ○ | ● | ● | Planned |
| Connection timeout, keepalive, cancellation | G1 | ● | ● | ● | ● | ● | Planned |
| Concurrent sessions | G1/G3 | ● | ● | ● | ● | ● | Planned |
| Daemon-owned sessions and attach/detach | G3 | ● | ● | ● | ● | ● | Planned |
| Input ownership and resize arbitration | G3 | ● | ● | ● | ● | ● | Planned |
| Jump hosts / ProxyJump | G7 | ● | ● | ● | ● | ● | Planned |
| Local/remote/dynamic port forwarding | G7 | ● | ● | ● | ● | ● | Planned |
| SSH certificates, hardware keys | G7+ | ● | ● | ● | ● | ● | Planned |
| tmux/resume persistence helper | post-beta | ● | ● | ● | ● | ● | Deferred |

## Terminal

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ANSI, UTF-8, CJK, wide/combining chars, true color | G4/G5 | ○ | ○ | ● | ● | ● | Planned |
| Alternate screen, cursor, scrollback, search | G5 | ○ | ○ | ● | ● | ● | Planned |
| Copy/paste, mouse reporting, bracketed paste | G4/G5 | ○ | ○ | ● | ● | ● | Planned |
| Escape-sequence and clipboard restrictions | G3/G5 | ● | ○ | ● | ● | ● | Planned |
| Configurable fonts, palette, cursor, terminal type, bell | G5/G6 | ○ | ○ | ● | ● | ● | Planned |

## SFTP

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| List, stat, upload, download, rename, delete, mkdir, chmod, symlinks | G7 | ● | ● | ● | ● | ● | Planned |
| Progress, cancellation, error recovery | G7 | ● | ● | ● | ● | ● | Planned |
| Transfer queue, drag-and-drop, concurrent transfers | G7 | ● | ○ | ● | ● | ● | Planned |
| Remote editing with conflict detection | G7 | ● | ○ | ○ | ● | ● | Planned |
| File preview and search/filter | G7/G10 | ● | ○ | ● | ● | ● | Planned |

## Vault

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Vault init/unlock/lock | G2 | ● | ● | ● | ● | ● | Planned |
| Password change, recovery key, KDF upgrades | G2 | ● | ● | ● | ● | ● | Planned |
| Key rotation | G2 | ● | ● | ● | ● | ● | Planned |
| Backup/restore, corruption recovery, migration | G2 | ● | ● | ● | ● | ● | Planned |
| OS keychain unlock, auto-lock | G2 | ● | ○ | ● | ● | ● | Planned |

## Synchronization

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Sync protocol, encrypted objects, device heads | G8 | ● | ● | ● | ● | ● | Planned |
| Local Folder provider | G8 | ● | ● | ● | ● | ● | Planned |
| GitHub Gist provider | G8 | ● | ● | ● | ● | ● | Planned |
| Conflicts and resolution UI | G8 | ● | ● | ● | ● | ● | Planned |
| Device enrollment, backup/recovery | G8 | ● | ● | ● | ● | ● | Planned |
| Google Drive provider (OAuth + PKCE, app data folder) | G9 | ● | ● | ● | ● | ● | Planned |
| WebDAV provider | G9 | ● | ● | ● | ● | ● | Planned |
| S3, Dropbox, OneDrive, Git, self-hosted providers | post-beta | ● | ● | ● | ● | ● | Deferred |

## Workspace, Themes, CLI, TUI, Web, Desktop

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Shared React/TS frontend, API client, xterm.js | G5 | ● | ○ | ○ | ● | ● | Planned |
| Dockview docking, splits, tabs, layout persistence | G6 | ○ | ○ | ● | ● | ● | Planned |
| Multiple workspaces, import/export | G6 | ● | ● | ● | ● | ● | Planned |
| Theme system, built-in light/dark, import/export | G6 | ● | ○ | ● | ● | ● | Planned |
| Command palette, status bar, keybindings | G6 | ○ | ○ | ● | ● | ● | Planned |
| CLI command set, JSON output, exit codes, completions | G1 | ● | ● | ○ | ○ | ○ | Planned |
| TUI host/session/vault/sync/SFTP workflows | G4 | ● | ○ | ● | ○ | ○ | Planned |
| Tauri 2 desktop packaging and native lifecycle | G5/G14 | ● | ○ | ○ | ○ | ● | Planned |

## Productivity, Extensions, AI

| Feature | Milestone | C | CLI | TUI | Web | Desktop | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Snippets with parameters and execution confirmation | G10 | ● | ● | ● | ● | ● | Planned |
| Local terminal | G10 | ● | ● | ● | ● | ● | Planned |
| Extension manifest, lifecycle, IPC, SDK | G11 | ● | ● | ● | ● | ● | Planned |
| Capability permissions, approval, revocation, audit | G11 | ● | ● | ● | ● | ● | Planned |
| Custom commands and panels | G11 | ● | ○ | ● | ● | ● | Planned |
| nxa integration adapter and assistant panel | G12 | ● | ○ | ○ | ● | ● | Planned |
| nxa mock adapter when interfaces unavailable | G12 | ● | ○ | ○ | ● | ● | Planned |

## Platform, Security, and Quality

| Feature | Milestone | Status |
| --- | --- | --- |
| Loopback-only web server, auth, CSP, origin checks | G3/G5 | Planned |
| Threat model, security tests, audit, recovery tests | G0/G13 | Planned |
| Cross-platform CI and packaging (macOS/Linux/Windows) | G0/G14 | Planned |
| Internationalization framework (en; zh-Hans/zh-Hant/ja reserved) | G5/G6 | Planned |
| Accessibility (keyboard, screen reader, contrast, reduced motion) | G6/G10 | Planned |
| Performance measurement and long-running tests | G13 | Planned |

Legend: ● primary surface, ○ secondary or partial surface, blank not applicable.
