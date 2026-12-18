# Product Vision

## 1. One-Sentence Definition

messh is a customizable, extensible, AI-ready SSH workspace that is useful as a standalone,
local-first SSH client without any account, cloud service, or AI dependency.

## 2. Problem

Technical users juggle multiple SSH clients that either:

- lock host configuration and credentials into proprietary cloud services and subscriptions,
- lack a modern multi-session terminal experience,
- cannot be customized into a personal operational workspace,
- treat AI integrations as mandatory or opaque,
- or expose powerful automation without usable permission boundaries.

Users need a fast native-feeling SSH workspace where they own their hosts, keys, and storage,
can synchronize encrypted data through storage they already control, and can optionally delegate
scoped remote tasks to an external coding agent such as nxa.

## 3. Product Positioning

> Local-first. Bring your own storage. Own your keys. Extend everything.

messh combines:

- Termius-style host management and usability.
- Modern terminal application performance and keyboard ergonomics.
- VS Code-style customizable docking workspaces.
- The privacy model of a local-first password manager.
- An extension model that grants explicit, scoped capabilities instead of unrestricted access.

## 4. Core Principles

1. **Local-first:** all core features work offline. No messh account is required.
2. **User-owned credentials:** secrets are encrypted locally in a versioned vault. Storage providers
   are untrusted transport and only ever see ciphertext.
3. **No mandatory cloud:** synchronization uses user-configured providers such as a local folder,
   GitHub Gist, Google Drive, or WebDAV.
4. **Security by default:** host key verification is always on, agent forwarding is off, the web
   server binds to loopback, extensions receive no permissions by default, and remote content never
   grants authority.
5. **Shared core, multiple frontends:** the Rust core owns SSH, sessions, vault, sync, and
   extensions. CLI, TUI, web, and desktop are clients of the same API.
6. **Open and replaceable:** stable versioned protocols, replaceable storage providers and SSH
   backends, and an out-of-process extension model.
7. **Mature components:** use proven libraries for SSH, terminal emulation, docking, and
   cryptography rather than reimplementing them.
8. **Incremental delivery:** every milestone produces verifiable, tested behavior.

## 5. Experience Pillars

### 5.1 Terminal First

The terminal workspace is the center of the application. Host browsing, vault, sync, SFTP, and
extensions exist to get the user into a productive remote session quickly and keep it reliable.

### 5.2 Persistent Sessions

A local daemon can own SSH sessions so that closing or restarting a frontend does not terminate a
running remote shell. Multiple authorized local clients can attach to the same session with
explicit input ownership and bounded output buffering.

### 5.3 Composable Workspace

Users arrange terminals, SFTP browsers, host trees, transfer queues, snippets, and extension panels
through a docking system, save multiple workspaces, and restore layouts independently of live
sessions.

### 5.4 Own Your Credentials

A random 256-bit Vault Master Key encrypts all sensitive records. It is wrapped by a password-derived
key using Argon2id and XChaCha20-Poly1305, optionally unlocked through the OS keychain, and never
exposed raw to frontends, extensions, or synchronization providers.

### 5.5 Bring Your Own Storage

Synchronization exports immutable encrypted objects with a device-scoped manifest protocol that does
not assume compare-and-swap support from the provider. Conflicts are preserved, never silently
discarded.

### 5.6 Explicit Extensions and AI

Extensions run out of process over authenticated local IPC with granular capabilities and user
approval. nxa integration is an optional extension. No AI capability receives raw SSH keys,
passwords, or unrestricted access to an interactive shell by default.

## 6. Target Users

- Developers and DevOps engineers operating many remote hosts.
- System administrators who value keyboard-driven efficiency and portability.
- Security-conscious users who refuse mandatory cloud credential storage.
- Power users who customize layouts, themes, keybindings, and automation.

Detailed personas are in [user-personas.md](user-personas.md).

## 7. Non-Goals

- A mandatory hosted backend or account system.
- Subscription billing, social features, or enterprise fleet management in the initial product.
- A full IDE or a replacement for nxa.
- Embedded LLM inference or a custom agent reasoning engine.
- An unrestricted native plugin ABI or extension marketplace.
- Custom SSH protocol, cryptographic primitive, terminal emulator, or docking engine
  implementations.
- Mobile applications in the initial milestones (the web UI remains responsive).

## 8. Differentiation

| Concern | Typical commercial client | messh |
| --- | --- | --- |
| Account | Required for sync | Never required |
| Credentials | Vendor cloud vault | Local encrypted vault; user-owned sync |
| Storage | Vendor-managed | Local folder, Gist, Drive, WebDAV, extensible |
| UI | Fixed layout | Dockable, themeable, keyboard-first workspace |
| Automation/AI | Opaque or vendor-locked | Optional external extension with scoped permissions |
| Extension model | Restricted or native plugins | Out-of-process capability-based extensions |
| Session continuity | Frontend-bound or proprietary | Daemon-owned sessions with explicit attach/detach |

## 9. Success Definition

A Public Beta is successful when a user can install messh, use it without creating an account,
securely manage hosts and keys, connect through real SSH servers, use TUI, web, and desktop
interfaces, customize themes/layouts/keybindings, transfer files via SFTP, synchronize encrypted
configuration through a user-owned provider, recover from ordinary sync failures, and use supported
extensions with explicit permissions.

Success metrics to collect during beta (not invented in advance):

- Successful connection rate against standard OpenSSH servers.
- Vault unlock latency and failure recovery behavior.
- Sync convergence and conflict preservation on two-device scenarios.
- Crash-free session and daemon uptime in long-running tests.
- Time to first SSH session from a fresh install.
- Accessibility and keyboard-only workflow completion.

## 10. Licensing Position

The repository already contains an MIT `LICENSE` (Copyright 2026 Lam K.). messh preserves that
license. Dependency licenses must be compatible with MIT distribution; see
[../security/supply-chain-security.md](../security/supply-chain-security.md).
