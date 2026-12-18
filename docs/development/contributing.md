# Contributing

## 1. Before You Start

- Read [../../README.md](../../README.md) (once created), [../product/scope.md](../product/scope.md),
  [coding-standards.md](coding-standards.md), and the architecture/security docs relevant to your
  change.
- Inspect the repository and working tree first; preserve existing valid work and unrelated
  changes. Do not rewrite history or force-push.
- Follow the repository license (MIT, see `LICENSE`). By contributing you agree your
  contributions are licensed under the same terms.
- Security vulnerabilities: do **not** open a public issue with exploit details. Use the process in
  `SECURITY.md` (or contact the maintainer privately if that file is not yet present). Include
  affected version, reproduction, and impact; avoid real credentials/data.

## 2. Development Workflow

1. Set up the environment per [setup.md](setup.md).
2. Pick an eligible task from [../roadmap/implementation-plan.md](../roadmap/implementation-plan.md)
   respecting dependencies and milestone order.
3. Read relevant specifications/ADRs; if a decision is unclear or significant, propose an ADR or
   discuss in the issue/PR before divergent implementation.
4. Implement the smallest complete solution with tests and security considerations.
5. Run formatting, linting, type checks, and relevant tests; fix failures.
6. Update documentation/progress tracker if behavior/status changed.
7. Commit atomically with a conventional English message.

## 3. Branches, Commits, and Pull Requests

- Default branch: `main` (or repository default). Work on feature branches when collaborating;
  autonomous development may commit directly on the working branch per task rules.
- Commit format (see [coding-standards.md](coding-standards.md)):

```text
feat(ssh): implement public key authentication
fix(vault): reject truncated backup archives
docs(design): document responsive docking behavior
test(sync): cover interrupted head updates
chore(deps): update russh to 0.x.y
```

- One logical change per commit; do not mix refactors with behavior changes; no generated/vendor
  dumps unless required.
- PR description: problem, approach, tests run with results, docs/ADRs updated, security
  considerations, screenshots for UI changes, and known limitations. Link the tracked task ID.
- Keep PRs reviewable; respond to review and do not merge with failing required checks.

## 4. Tests and Quality Gates

- Required before merging/committing a task:
  - Rust: `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`,
    relevant `cargo test`/integration tests.
  - Frontend: typecheck, lint, unit/component tests, relevant Playwright e2e, production build.
  - Dependency audits (`cargo audit`, `cargo deny check`, `pnpm audit`) where dependencies change
    or CI requires.
- Add tests for success, failure, and security-sensitive paths. Bug fixes include regression tests.
- Tests must not use real credentials or external services; use fixtures/fakes documented in
  [testing.md](testing.md).
- Do not disable/skip tests or globally suppress warnings to pass; document genuine blockers.

## 5. Documentation and ADRs

- Code changes that alter behavior update the matching docs/spec under `docs/` in the same change.
- Persisted/wire format changes update specifications and include migration/compat tests.
- Significant architectural decisions (storage, crypto, transport, sync, extension sandboxing,
  nxa boundary, UI stack) get an ADR in `docs/adr/` following `docs/adr/README.md`.
- Record assumptions, limitations, and unverified items honestly; never invent test results,
  benchmarks, or completed implementations.

## 6. Security Review Expectations

Changes touching any of the following require explicit security consideration and tests:

- Vault cryptography, key derivation, backup/recovery, key rotation.
- SSH authentication, host verification, agent use, forwarding, SFTP file operations.
- Session ownership, terminal stream parsing/flow control, escape restrictions.
- IPC tokens/socket permissions, web auth/CORS/CSRF/CSP/Origin/Host validation.
- Sync encryption, merge/conflict logic, rollback detection, provider auth/token handling.
- Extensions permissions, approvals, protocol isolation, nxa integration boundaries.

Rules: deny by default; never expose secrets in logs/errors/API unsolicited; validate untrusted
input with bounds; add negative tests; update threat model/security docs when assumptions change.

## 7. UI and Accessibility Contributions

- Use design tokens/components from the design system; no raw colors/copied assets.
- Keyboard operation and focus management are required; add accessible labels/roles and test
  dialogs/lists with keyboard-only flows.
- Strings go through i18n; handle text expansion and CJK/IME where relevant.
- Include responsive behavior per [../design/responsive-layout.md](../design/responsive-layout.md)
  and verify at key breakpoints for layout changes.

## 8. Dependencies and Licensing

- Prefer existing, maintained, permissively licensed crates/packages; justify new dependencies
  (purpose, maintenance, license, size, security) in the PR/ADR when significant.
- Verify compatible licenses (MIT/Apache-2.0/BSD-style; avoid GPL/AGPL/unknown without approval);
  update notices if required. Do not add dependencies with incompatible terms or unclear
  provenance.
- Pin lockfiles; avoid duplicate/unmaintained crates; run audits and keep the supply-chain doc
  updated for notable choices.
- Do not copy code/assets from other SSH clients or proprietary products; write original code and
  assets (icons per design system).

## 9. Reporting Bugs and Requesting Features

- Bug report: version/commit, OS, interface (CLI/TUI/web/desktop), steps to reproduce,
  expected/actual, stable error code, redacted logs/`messh doctor --json`. Never include passwords,
  private keys, tokens, vault files, or unredacted terminal output.
- Feature request: user problem, proposed behavior, affected scope/requirements, alternatives
  considered. Check [../product/scope.md](../product/scope.md) and
  [../product/feature-matrix.md](../product/feature-matrix.md) before proposing new scope; beta
  scope changes require explicit justification.

## 10. Community Conduct

- Be respectful, technical, and constructive. Assume good faith; focus on reproducible evidence
  and user impact. Harassment or discrimination is not tolerated. Maintainers may moderate
  discussions to keep collaboration safe and productive.
