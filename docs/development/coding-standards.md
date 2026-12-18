# Coding Standards

## 1. General

- All code, comments, identifiers, commit messages, documentation, and error messages are written
  in English.
- Prefer clarity and maintainability over cleverness. Keep functions focused; avoid giant modules.
- Security-sensitive code (vault, auth, IPC validation, terminal escape handling, sync merge,
  extension permissions) requires extra tests and review.
- No secrets, tokens, real hostnames/credentials, or personal data in source, tests, fixtures, or
  logs.
- No telemetry, hidden network calls, or undocumented background activity.
- Comments explain intent/constraints/invariants, not restate code. Document security decisions and
  non-obvious tradeoffs.

## 2. Rust

### Toolchain and Formatting

- Stable Rust, edition 2024 when toolchain is pinned in G0 (document exact MSRV/toolchain in
  `rust-toolchain.toml`).
- `cargo fmt --all` mandatory; CI checks formatting.
- `cargo clippy --workspace --all-targets -- -D warnings`; any `#[allow]` requires a nearby
  justification comment and should be narrow.
- No `unsafe` unless justified by an ADR/review, isolated in a small module with safety comments
  and tests. Prefer safe libraries.

### Structure and APIs

- Workspace crates follow dependency direction in
  [../architecture/component-design.md](../architecture/component-design.md). Core does not depend
  on UI/server frameworks.
- Public APIs documented with rustdoc for non-trivial types/functions; errors and panics behavior
  documented.
- Use newtypes for IDs, revisions, and secret handles to prevent mix-ups.
- Avoid premature abstraction; introduce traits at real boundaries (SSH backend, storage provider,
  keychain, clock/IDs for tests).
- Keep modules cohesive; split large files before they become unmaintainable.

### Error Handling

- Libraries use `thiserror` typed errors mapped to stable API/extension error codes; binaries may
  use `anyhow` at the outer boundary with context.
- No `unwrap()`/`expect()` in production paths except for invariants with a comment and test, or
  in tests/tooling. Handle I/O, parsing, and external input errors explicitly.
- Never include secrets/credentials/terminal contents in error messages or logs.
- Avoid panics on untrusted input (network, files, IPC, terminal bytes, database content); use
  checked parsing and bounded allocation.

### Async and Concurrency

- Tokio runtime; never block async worker threads with file/CPU/network sync operations — use
  `spawn_blocking` or dedicated tasks where needed (Argon2id, large file work).
- Use cancellation tokens/timeouts for network and long operations; clean up tasks on
  cancellation/drop.
- Prefer bounded channels/queues (`mpsc::channel(n)`) and explicit backpressure; no unbounded
  channels for sessions, events, transfers, extensions.
- Shared state uses minimal locking; never hold locks across `.await`; document lock ordering where
  multiple locks exist.
- Spawned tasks are tracked/abortable on shutdown; no detached tasks that outlive their owner
  without explicit design.

### Secrets and Logging

- Use `secrecy`/`zeroize` wrappers for keys/passwords/tokens; avoid `Clone`/`Debug` on secrets.
- Tracing macros must not log request bodies that may contain credentials or terminal data.
  Sensitive fields are redacted by type or explicit field omission.
- Use typed redaction and tests that scan logs/errors for fixture secrets.

### Database

- SQLx queries with migrations in `crates/store/migrations`; no string-interpolated SQL with
  untrusted values (bind parameters).
- Transactions for multi-step mutations; keep transactions short and never hold across network or
  SSH I/O.
- Schema changes follow the migration rules in
  [../specifications/data-model.md](../specifications/data-model.md).

### Testing

- Unit tests near code (`#[cfg(test)]`), integration tests under crate `tests/`/workspace tests.
- Deterministic tests: inject clock/IDs, use temp dirs, avoid real network; SSH tests use local
  fixtures as documented.
- Every bug fix/security fix includes a regression test.
- Test names describe behavior and expected outcome.

## 3. TypeScript and React

### Tooling

- Strict TypeScript (`strict`, `noUncheckedIndexedAccess` where practical); no `any` in production
  code (use `unknown` + validation). ESLint/Prettier (or chosen formatter) enforced by CI.
- Shared API types in `packages/api-client`; validate external data at boundaries (API responses
  trusted schema but still handle errors gracefully; imported workspaces/themes/extensions validated
  strictly).
- No `dangerouslySetInnerHTML`, `eval`, `new Function`, or dynamic script injection for untrusted
  content.

### Components and State

- Functional components with hooks; keep components focused; split large panels.
- Server state via TanStack Query with invalidation from API events; local UI/workspace state via
  Zustand stores with narrow selectors to avoid excessive rerenders.
- Terminal output rendered by xterm.js outside React rerender paths; batch writes; no per-chunk
  state updates.
- All user-facing strings go through the i18n layer, not hardcoded in components.
- Use design tokens/CSS variables from the design system; no raw colors except in token definitions.
- Accessibility: semantic elements, labels, focus management, keyboard handlers with equivalents
  for pointer actions; follow [../design/accessibility.md](../design/accessibility.md).

### Security

- Treat terminal output, host names, remote files, provider errors, and extension/remote content as
  untrusted: render as text, sanitize control characters, bound lengths.
- Never store secrets/tokens in `localStorage`/`sessionStorage`; session cookie is HttpOnly.
- Use the API client for auth/CSRF headers; do not bypass origin/auth protections.
- CSP must remain strict; any change weakening it requires security review/ADR.

## 4. Naming and File Organization

- Rust: `snake_case` modules/functions, `CamelCase` types, `SCREAMING_SNAKE_CASE` constants;
  crates prefixed `messh-`.
- TypeScript: `camelCase` variables/functions, `PascalCase` components/types, files kebab-case or
  consistent project convention established in G0.
- Test files named after subject (`session_manager_test.rs`, `HostEditor.test.tsx`).
- Documentation files lowercase kebab-case matching the required structure.

## 5. Database and Wire Format Changes

- Any persisted or wire format change updates the relevant specification under `docs/specifications/`
  in the same commit and adds migration/compat tests.
- Version fields are mandatory; unknown future versions fail safely.
- Backward-compatible additive changes are preferred; breaking changes require new API/schema
  versions and ADRs.

## 6. Git and Commit Standards

- Commit messages in English, imperative, conventional style documented in the master plan:

```text
feat(ssh): implement public key authentication
fix(vault): reject nonce reuse in record encryption test harness
docs(architecture): define session ownership
test(sync): cover corrupted remote object handling
```

- One commit per completed atomic task where practical; small, reviewable commits.
- Do not commit private keys, passwords, OAuth tokens, local vaults/databases, build artifacts,
  temporary files, or unrelated changes.
- Do not rewrite existing history or force push; do not auto-push/publish.
- Before committing: inspect diff, run relevant tests/checks, verify no secrets, update progress
  docs when a task/milestone changes.

## 7. Documentation and ADRs

- Update relevant docs with behavior changes; do not leave documentation contradicting code.
- Significant architectural decisions get an ADR in `docs/adr/` (context, decision, consequences,
  alternatives) and are linked from related docs.
- Record assumptions and limitations honestly; do not claim tests/benchmarks that were not run.

## 8. Review Checklist

1. Scope matches the task/requirements; no unrelated changes.
2. Tests cover success, failure, security cases; all pass.
3. Error handling and resource cleanup verified (no unbounded buffers/leaks).
4. Secrets/logging/redaction rules satisfied.
5. Authorization enforced in core, not just UI.
6. API/spec/doc updates consistent.
7. Migrations/versioning handled.
8. Accessibility/i18n considered for UI changes.
9. Dependencies justified and license/security checks considered.
10. Progress tracker and ADRs updated when applicable.
