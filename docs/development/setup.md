# Development Setup

## 1. Current Repository State

The repository currently contains documentation (`docs/`) and the MIT `LICENSE`. The Rust
workspace, frontend workspace, CI workflows, and tests are created in the G0 scaffolding tasks (see
[../roadmap/implementation-plan.md](../roadmap/implementation-plan.md)). Commands below describe
the target development workflow and become directly runnable as those tasks complete.

Environment observed for this documentation baseline (January 2026):

- OS: macOS ARM64 (Darwin 25.3.0)
- Node.js: v22.14.0
- pnpm: 10.12.4
- git: 2.50.1
- sqlite3: 3.51.0
- Rust/cargo: **not installed** in the observed environment (install before G0 Rust tasks).

## 2. Required Toolchains

| Tool | Version target | Notes |
| --- | --- | --- |
| Rust | Current stable (pin in `rust-toolchain.toml` during G0) | Install via rustup; include rustfmt and clippy |
| Node.js | 20 LTS or newer (22 observed) | Frontend build/test |
| pnpm | 9+ (10.12 observed) | Only supported package manager; lockfile committed |
| Git | Current stable | Commit signing optional |
| SQLite CLI | 3.x | Debug/inspection only; bundled library used by app |
| OpenSSH server | For integration fixtures | Containerized or local loopback sshd with generated test keys |
| Container runtime (optional) | Docker/Podman | SSH/SFTP fixtures; local sshd acceptable |
| Tauri prerequisites | Per platform | See §4 |

Optional recommended tools: `cargo-nextest`, `cargo-audit`, `cargo-deny`, `cargo-watch`, `just`
or a task runner if adopted in G0 (document actual scripts).

## 3. Install Rust and Node

```bash
# Rust (rustup) — adjust to the pinned toolchain once rust-toolchain.toml exists
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup component add rustfmt clippy
rustup toolchain install stable

# Optional quality tools
cargo install cargo-nextest cargo-audit cargo-deny

# Node (via nvm/fnm or system package manager); Node 20+ required
node --version
corepack enable
pnpm --version   # or: npm install -g pnpm

# SSH fixture tools
ssh -V
docker --version || podman --version   # optional
```

## 4. Platform Prerequisites

### macOS

- Xcode Command Line Tools: `xcode-select --install`.
- Tauri uses system WKWebView; no extra WebView install needed.
- Code signing/notarization only needed for release builds.

### Linux (Debian/Ubuntu example; adapt to distro)

- `build-essential pkg-config libssl-dev` (or use rustls to avoid OpenSSL where possible).
- Tauri/WebKitGTK dependencies (names per distro): `libwebkit2gtk-4.1-dev libgtk-3-dev
  libayatana-appindicator3-dev librsvg2-dev patchelf`.
- A running SSH server for local fixtures if not using containers.

### Windows

- Visual Studio Build Tools (C++ workload) / MSVC toolchain.
- WebView2 Runtime (installed by default on current Windows; document bootstrapper for older
  systems).
- OpenSSH client/agent optional for agent tests; Git Bash optional but not required.

## 5. Build and Test Workflow (Target Layout)

```bash
# From repository root once workspace exists
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace                 # or: cargo nextest run
cargo audit
cargo deny check

pnpm install --frozen-lockfile
pnpm -C apps/web typecheck
pnpm -C apps/web lint
pnpm -C apps/web test
pnpm -C apps/web build
```

Frontend workspace commands may be defined as root pnpm scripts (for example `pnpm dev`, `pnpm
test`, `pnpm e2e`) in G0; documented in the root `README.md` once implemented.

## 6. Running Locally

- `cargo run -p messh-cli -- --help` (once crates exist).
- TUI: `cargo run -p messh-cli -- tui`.
- Daemon: `cargo run -p messh-cli -- daemon start`; status/stop with corresponding commands.
- Web: `cargo run -p messh-cli -- web` (serves built frontend assets; dev mode uses Vite dev server
  proxied to the local API).
- Desktop: `pnpm -C apps/desktop tauri dev` (requires Rust + Tauri CLI prerequisites).
- Portable/test isolation: set `MESSH_HOME=/tmp/messh-test` to avoid touching real user data;
  tests always use temporary directories.

## 7. SSH Test Fixtures

- Integration tests must not use public SSH servers or real user credentials.
- Preferred fixture options:
  1. Containerized OpenSSH server built from a pinned image/digest with generated host keys and
     test user keys in a temporary directory.
  2. Local `sshd` on a loopback ephemeral port with a temporary config/keys when container runtime
     is unavailable; scripts must not modify system sshd configuration.
- Fixtures generate throwaway keys (for example `ssh-keygen -t ed25519`) and clean up temporary
  files.
- Tests covering host fingerprint mismatch generate two distinct host keys and swap them.

## 8. Environment Variables for Development

- `MESSH_HOME` — isolated portable data/config root.
- `MESSH_LOG` — tracing filter; never logs secrets.
- `MESSH_LOG_FORMAT=json` — structured logs.
- `MESSH_DAEMON_SOCKET` — alternate socket/pipe path for tests.
- `RUST_LOG` is not used; `MESSH_LOG` is authoritative.
- Never set real credentials in environment variables for messh commands.

## 9. Reproducibility

- Commit `Cargo.lock`, `pnpm-lock.yaml`, `rust-toolchain.toml`, and `.nvmrc`/`packageManager`
  field once created.
- CI uses locked/frozen installs and pinned GitHub Actions by SHA.
- Document any native library versions required for Tauri/build on each platform in this file and
  release docs.

## 10. Troubleshooting

- `cargo` not found: install via rustup and restart shell/source env file.
- Tauri Linux build fails: install WebKitGTK/GTK dev packages listed for your distro.
- Fixture SSH connection refused: check temporary sshd config/port and firewall; tests should
  allocate loopback ephemeral ports and wait for readiness.
- Database locked in tests: ensure tests use separate `MESSH_HOME`/temp directories and daemon test
  harness cleans up child processes.
- Frontend native module issues: ensure correct Node version and run `pnpm install --frozen-lockfile`
  (avoid mixing npm/yarn lockfiles).
