# 0001 — Rust Core Workspace with Shared TypeScript Frontend

- **Status:** Accepted

## Context

messh needs a secure, portable, resource-efficient SSH client with CLI, TUI, daemon, web, and
desktop interfaces. SSH, cryptography, PTY handling, and persistent sessions require native
performance and memory safety. Graphical interfaces benefit from a mature web component ecosystem
and one shared codebase for web and desktop.

## Decision

- Implement the core (domain, SSH, vault, storage, sync, session manager, API, extension host, nxa
  adapter, CLI, TUI, daemon) in a Rust Cargo workspace using stable Rust and Tokio. Crate
  boundaries follow `docs/architecture/component-design.md`; core crates must not depend on UI or
  server frameworks.
- Implement one React + TypeScript frontend shared by the browser web UI and the Tauri 2 desktop
  shell; the desktop wrapper exposes only minimal allowlisted commands.
- Use pnpm for the JavaScript workspace and commit lockfiles (`Cargo.lock`, `pnpm-lock.yaml`) plus
  pinned toolchains (`rust-toolchain.toml`, Node `.nvmrc`/packageManager field) during G0.
- Frontends communicate with the core through the documented API/IPC and event protocols; the TUI
  runs as a daemon client while CLI has embedded and daemon modes.

## Consequences

- Native core can enforce security invariants (host verification, vault usage, permissions) in one
  place for all frontends; TUI and GUI share behavior through the daemon.
- Two language toolchains must be maintained in development and CI; shared wire types require
  generated/client-maintained TypeScript types checked against API specs/tests.
- Tauri/WebView and Rust system dependencies affect packaging; platform prerequisites documented in
  development setup.
- Alternative considered: Electron/Node core (rejected: larger attack surface/resource use, weaker
  native SSH/PTY integration, harder memory safety); separate native GUIs per platform (rejected:
  duplicated UI and inconsistent behavior).
