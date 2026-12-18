# messh

messh is a local-first, cross-platform SSH workspace: a secure SSH client with a scriptable CLI,
a keyboard-driven TUI, a browser web UI, and a Tauri desktop application, all sharing one Rust core
and daemon-managed sessions. It supports an encrypted local credential vault, user-owned encrypted
synchronization, SFTP, forwarding, customizable workspaces/themes, a permissioned extension system,
and optional nxa integration. No account or messh-hosted service is required.

## Status

**Documentation baseline only.** No Rust workspace, frontend application, tests, or packaged
artifacts exist yet. The documentation under [`docs/`](docs/) covers the architecture, security
model, specifications, design, development workflow, and roadmap/task tracker for the G0–G15
milestones. See [`docs/roadmap/progress.md`](docs/roadmap/progress.md) for the accurate current
state and next task.

## Documentation

Start with [`docs/README.md`](docs/README.md). Key entry points:

- [`AGENTS.md`](AGENTS.md) — working rules for automated and human contributors.
- [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) — concise resume context and current blockers.
- [`ROADMAP.md`](ROADMAP.md) — milestone overview and links.
- [`docs/product/`](docs/product/) — vision, requirements, feature matrix, personas, workflows, scope.
- [`docs/architecture/`](docs/architecture/) and [`docs/security/`](docs/security/) — system design
  and threat/security model.
- [`docs/specifications/`](docs/specifications/) — versioned formats and protocols (API, events,
  vault, terminal stream, sync protocol/provider API, extensions, workspace).
- [`docs/design/`](docs/design/) — design system, desktop/web/TUI, responsive layout,
  customization, accessibility.
- [`docs/development/`](docs/development/) — setup, coding standards, testing, debugging, release,
  contributing.
- [`docs/roadmap/`](docs/roadmap/) — milestones, task plan, acceptance criteria, known limitations,
  progress.
- [`docs/adr/`](docs/adr/) — Architecture Decision Records 0001–0010.
- [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md) — original product/engineering brief.

## Planned Toolchain

Stable Rust (Tokio; russh; SQLx/SQLite; Axum; Ratatui/TUI) and Node 20+/pnpm with React,
TypeScript, Vite, Tailwind CSS, xterm.js, Dockview, and Tauri 2. Exact versions are pinned during
G0 and documented in [`docs/development/setup.md`](docs/development/setup.md).

## License

MIT — see [`LICENSE`](LICENSE).
