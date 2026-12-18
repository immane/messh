# PROJECT_CONTEXT.md

This file gives a new contributor or coding agent enough context to resume work without reading
any conversation history. Keep it current at the end of each work session.

## Product in One Paragraph

**messh** is a local-first, cross-platform SSH workspace with a Rust core and shared interfaces:
CLI, TUI, browser web UI, and Tauri 2 desktop app. Features: SSH with strict host verification;
encrypted local credential vault; daemon-owned persistent sessions attachable by multiple clients;
xterm.js/vt100 terminal streaming with backpressure; SFTP; port forwarding and jump hosts;
user-owned encrypted sync (local folder, GitHub Gist, Google Drive, WebDAV); customizable docking
workspaces, themes, keybindings and snippets; permissioned out-of-process extensions; optional nxa
integration. No account, no official server, no telemetry. License: MIT.

## Current Repository State (as of documentation baseline)

- Present: `LICENSE`, `docs/MASTER_PLAN.md`, complete documentation tree under `docs/`, and root
  governance files (`README.md`, `AGENTS.md`, `PROJECT_CONTEXT.md`, `ROADMAP.md`, `CHANGELOG.md`,
  `SECURITY.md`, `CONTRIBUTING.md`, `.gitignore`).
- **Not present:** Rust workspace/crates, frontend workspace/apps, CI workflows, tests, build
  scripts, packaged artifacts.
- Environment observed: macOS ARM64; Node v22.14.0; pnpm 10.12.4; git 2.50.1; sqlite3 3.51.0;
  **Rust/cargo not installed**.
- Git: initial commit `ea51687 Initial commit` preceded this documentation; these files are
  uncommitted unless a later commit exists. No tests have been run (no test suite exists).
- Detailed status/task table: [`docs/roadmap/progress.md`](docs/roadmap/progress.md),
  [`docs/roadmap/implementation-plan.md`](docs/roadmap/implementation-plan.md).

## Architecture at a Glance

- **Core crates (Rust):** domain/types/errors, config/paths, storage (SQLite + SQLx migrations),
  vault (Argon2id KEK → VMK → HKDF record/sync keys; XChaCha20-Poly1305), SSH engine (russh behind
  transport abstraction; host verification before auth), session manager/daemon (PTY, terminal
  stream, ownership, bounded buffers/credit flow control), SFTP/transfers, sync engine + providers
  (per-device heads, immutable encrypted objects/manifests, three-way merge, conflict records),
  extension host (out-of-process, JSON-RPC, default-deny grants), nxa adapter, API/IPC server
  (Unix socket/named pipe + loopback HTTP/WS), CLI, TUI (Ratatui/tui-term/vt100).
- **Frontend:** shared React/TS/Vite/Tailwind app (TanStack Query, Zustand, xterm.js, Dockview at
  runtime with messh's own versioned workspace tree, i18n), wrapped by Tauri 2 with minimal
  allowlisted commands.
- **Security invariants:** never plaintext secrets in DB/logs/errors/remote storage; host key
  mismatch fails before auth and cannot auto-accept; vault locked blocks secret use; IPC
  owner/token checks; web origin/Host/CSRF/CSP/cookie protections; extension/nxa approve-by-default
  and prompt-injection resistance; bounded resource use.

## Key Documentation

- Index/normative rules: [`docs/README.md`](docs/README.md)
- Rules for agents: [`AGENTS.md`](AGENTS.md)
- Requirements/scope/matrix: [`docs/product/`](docs/product/)
- Architecture/security: [`docs/architecture/`](docs/architecture/), [`docs/security/`](docs/security/)
- Formats/protocols: [`docs/specifications/`](docs/specifications/) (data model, config, API,
  event protocol, terminal stream, vault, sync protocol, sync provider API, extension API,
  workspace)
- UI/design: [`docs/design/`](docs/design/)
- Development: [`docs/development/setup.md`](docs/development/setup.md), `coding-standards.md`,
  `testing.md`, `debugging.md`, `release.md`, `contributing.md`
- Roadmap: [`docs/roadmap/milestones.md`](docs/roadmap/milestones.md) (G0–G15),
  `implementation-plan.md`, `acceptance-criteria.md`, `known-limitations.md`, `progress.md`
- Decisions: [`docs/adr/`](docs/adr/) (0001–0010)

## Next Recommended Task

**G0-T05** — install Rust stable (rustup), create `rust-toolchain.toml` and the Cargo workspace/crate
skeletons per [`docs/architecture/component-design.md`](docs/architecture/component-design.md);
then G0-T06 (shared types/errors/IDs), G0-T07 (frontend scaffold with design tokens), G0-T08/T09
(CI + test infrastructure). G0-T01–T04/T11 and root files are complete (documents only).

## Blockers and Items to Verify

- Rust toolchain absent in observed environment → install before Rust tasks.
- nxa external interfaces not yet inspected (G12-T01); if unavailable, complete adapter contract +
  mock integration and document the limitation; standalone SSH client must be unaffected.
- Gist CAS/atomicity semantics and Drive OAuth scope/verification constraints require verification
  in G8/G9 and updates to capability flags/limitations.
- Signing/notarization credentials and OAuth client setup are external prerequisites for G9/G14.
- No performance numbers or test results exist yet; measure and record evidence honestly before
  setting targets or claiming completion.
- Remote web access beyond loopback remains disabled unless explicitly configured with TLS/auth;
  TLS design/implementation requires a future ADR before claiming support.

## Working Agreement

Follow [`AGENTS.md`](AGENTS.md) and [`docs/development/coding-standards.md`](docs/development/coding-standards.md).
Never commit secrets/real credentials; use hermetic fixtures. Update
[`docs/roadmap/progress.md`](docs/roadmap/progress.md) and this file after significant work. Do not
push/publish without explicit authorization. Do not claim success without running verification.
