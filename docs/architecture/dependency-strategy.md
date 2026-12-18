# Dependency Strategy

## 1. Policy

- Prefer mature, actively maintained libraries over custom implementations.
- Do not implement SSH, cryptographic primitives, terminal emulation, or docking from scratch unless
  no suitable library exists and an ADR justifies it.
- Verify before adoption: license compatibility with MIT, maintenance status, platform support,
  security history, API stability, transitive dependency weight/duplication, and required native
  system libraries.
- Pin exact dependency versions in lockfiles (`Cargo.lock`, `pnpm-lock.yaml`). Use caret/tilde ranges
  in manifests with review on updates.
- Avoid overlapping libraries that solve the same problem (for example two HTTP clients or two
  terminal emulators) unless a boundary requires it.
- New dependencies require justification in the pull request/commit and must pass `cargo deny` and
  audit checks in CI.

## 2. Candidate Rust Dependencies

Versions are not claimed here; select the current stable compatible version at implementation time
and record the actual version and license verification in the relevant `Cargo.toml` and ADR if the
choice is significant.

| Crate | Purpose | Preferred candidate | Notes |
| --- | --- | --- | --- |
| `tokio` | Async runtime | Tokio | Multi-threaded runtime for daemon; controlled blocking tasks via `spawn_blocking` |
| `russh` / `russh-sftp` | SSH transport and SFTP | russh, russh-sftp | Primary backend behind abstraction; verify algorithm/key support and maintenance |
| `ssh-key` | Key parsing/encoding | ssh-key | OpenSSH/PEM key formats; no custom crypto |
| `portable-pty` | Local terminal PTY | portable-pty | Local terminal feature; platform PTY differences |
| `axum` / `tower` | HTTP/WS server | Axum, tower | HTTP/1.1 and WebSocket over TCP and UDS; middleware for auth/limits |
| `hyper` / `reqwest` | HTTP clients | hyper/reqwest | Provider HTTP requests; support UDS client via hyper if required |
| `serde`, `serde_json`, `toml` | Serialization | serde ecosystem | JSON API/formats; TOML config |
| `sqlx` | SQLite persistence | sqlx (sqlite) | Async pool, migrations, compile/runtime query checks; evaluate embedded SQLite bundling |
| `clap` | CLI parsing | clap | Completions, help, shell integration |
| `tracing` / `tracing-subscriber` | Logging | tracing | Structured logs with redaction |
| `thiserror` / `anyhow` | Errors | thiserror, anyhow | `thiserror` in libraries; `anyhow` only at binary boundaries |
| `ratatui` / `crossterm` | TUI | ratatui, crossterm | TUI rendering and terminal control |
| `tui-term` + `vt100` | Terminal widget/emulator | tui-term, vt100 | Verify CJK, true color, and escape coverage; swap if insufficient |
| `oauth2` | OAuth flows | oauth2 | PKCE and device flow support |
| `argon2` | KDF | argon2 | Argon2id |
| `chacha20poly1305` | AEAD | chacha20poly1305 | XChaCha20-Poly1305 |
| `hkdf` / `sha2` | Key derivation/hashing | hkdf, sha2 | Derive subkeys and fingerprints |
| `zeroize` / `secrecy` | Secret memory handling | zeroize, secrecy | Best-effort zeroization; no false guarantees |
| `keyring` | OS keychain | keyring | Platform differences isolated behind trait |
| `uuid` / `getrandom` | IDs and CSPRNG | uuid (v7), getrandom | CSPRNG from OS |
| `directories` | OS paths | directories or dirs | Config/data/cache/runtime resolution |
| `base64`, `hex` | Encoding | base64, hex | Envelope encoding |
| `fs2` or platform locks | Single-instance locks | evaluate | Daemon lock file |
| `tempfile` | Test/temporary files | tempfile | Tests and safe temp handling |
| `async-trait` | Async traits | async-trait | Where native async traits are insufficient |
| `futures` | Stream utilities | futures | Bounded channel/stream adapters |
| `bytes` | Byte buffers | bytes | Terminal stream frames |

Verify `russh` and related crates actively support required algorithms (key exchange, ciphers,
host key types, certificates/hardware keys later) and have a security response process.

## 3. Candidate Frontend Dependencies

| Package | Purpose | Notes |
| --- | --- | --- |
| `react`, `react-dom` | UI | Shared web/desktop |
| `typescript` | Types | Strict mode |
| `vite` | Build/dev | Frontend workspace |
| `tailwindcss` | Styling | Design tokens via CSS variables |
| `shadcn/ui` | Component primitives | Accessible primitives customized to messh style |
| `@xterm/xterm` and addons | Terminal | Fit, search, web-links (restricted), clipboard handling |
| `dockview` | Docking workspace | Layout serialization versioned by our workspace schema |
| `zustand` | Local state | UI/workspace state |
| `@tanstack/react-query` | Server cache | Invalidation through API events |
| `monaco-editor` or lighter alternative | Text editing | Evaluate bundle/perf; may replace with CodeMirror if justified |
| `lucide-react` | Icons | Consistent 16/20 px icons |
| `vitest`, `@testing-library/react` | Unit/component tests | Frontend tests |
| `playwright` | End-to-end tests | Browser e2e against test server |
| `i18next` or equivalent | i18n | No hardcoded UI strings in components |

Package manager: **pnpm** (lockfile committed). Do not commit a second package manager lockfile.

## 4. Desktop Dependencies

- Tauri 2 with system WebView (WKWebView on macOS, WebView2 on Windows, WebKitGTK on Linux).
- Minimal Tauri plugin set; no shell/open-execution plugin by default. Any plugin must be justified
  and capability-scoped in `tauri.conf.json`/capabilities.
- Linux packaging requires WebKitGTK and related system libraries; document in
  [../development/setup.md](../development/setup.md).

## 5. Development and CI Dependencies

- `cargo fmt`, `clippy`, `cargo nextest` (where available), `cargo audit`, `cargo deny`.
- GitHub Actions pinned to commit SHAs where practical.
- Dependabot or equivalent for Cargo, pnpm, and GitHub Actions updates.
- Containerized OpenSSH fixture image/scripts for SSH/SFTP integration tests.

## 6. License Policy

- Project license: MIT (existing `LICENSE`).
- Allowed dependency licenses: MIT, Apache-2.0, BSD-2/3-Clause, ISC, Zlib, Unicode-3.0, MPL-2.0
  only with legal review for file-level obligations, and compatible dual licenses.
- Disallowed without explicit ADR and legal review: GPL, AGPL, LGPL (static linkage concerns),
  SSPL, BUSL, unknown/custom licenses.
- `cargo deny` config enforces license allowlist and advisories. Frontend license checks use a
  package manager equivalent or license-checker in CI.
- Record third-party notices where required by dependency licenses in release artifacts.

## 7. Evaluation Checklist for a New Dependency

1. Does an existing dependency already cover this?
2. License compatible and verified from crate/package metadata?
3. Maintained (recent release, issue responsiveness, security policy)?
4. Works on macOS, Linux, Windows (and ARM64 where practical)?
5. Native build requirements acceptable for users and CI?
6. API stability and Rust MSRV/Node compatibility?
7. Transitive dependency duplication/size acceptable?
8. Security history reviewed; advisories checked?
9. Does it introduce network/telemetry behavior? (Reject hidden telemetry.)
10. Documented in the dependency table/ADR with the actual selected crate or package name.
