# Architecture Decision Records

This directory records significant architectural decisions for messh. An ADR is required when a
decision affects storage formats, cryptography, security boundaries, transport/protocol design,
major dependencies, extension/nxa isolation, or cross-cutting UI architecture.

## Format

Each ADR is a Markdown file named `NNNN-short-title.md` and contains:

- **Status:** Proposed | Accepted | Superseded by NNNN | Deprecated
- **Context:** problem, constraints, requirements
- **Decision:** chosen approach and scope
- **Consequences:** positive, negative, follow-up work
- **Alternatives considered:** options and why not chosen

ADRs are immutable once accepted except for status updates; a changed decision is recorded in a new
ADR that supersedes the old one. Implementation must stay consistent with accepted ADRs; conflicts
are documentation defects (see [../README.md](../README.md)).

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-workspace-and-toolchain.md) | Rust core workspace with shared TypeScript frontend | Accepted |
| [0002](0002-storage-sqlite.md) | SQLite + SQLx local storage, not synced as a file | Accepted |
| [0003](0003-vault-cryptography.md) | Vault key hierarchy, Argon2id, XChaCha20-Poly1305 | Accepted |
| [0004](0004-ssh-backend.md) | russh native SSH backend behind transport abstraction | Accepted |
| [0005](0005-daemon-ipc-sessions.md) | Persistent daemon, local IPC, daemon-owned sessions | Accepted |
| [0006](0006-sync-protocol.md) | Bring-your-own-storage encrypted sync protocol | Accepted |
| [0007](0007-extension-sandbox.md) | Out-of-process default-deny extensions and nxa boundary | Accepted |
| [0008](0008-frontend-stack.md) | Shared React/Vite/Tailwind frontend, xterm.js, Dockview, Tauri 2 | Accepted |
| [0009](0009-portable-paths.md) | OS-conventional paths with portable `MESSH_HOME` override | Accepted |
| [0010](0010-sync-providers.md) | Capability-based provider API; local folder and Gist first | Accepted |

Reserved topic placeholders (create new ADR numbers when decisions are actually made):
community theme curation/marketplace, extension registry/signing, HTTPS for explicitly enabled
remote web access, auto-update/signing infrastructure, and additional sync providers.
