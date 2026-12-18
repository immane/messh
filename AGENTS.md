# AGENTS.md — Working Rules for Contributors and Coding Agents

These rules apply to any automated or human contributor working in this repository. They derive
from [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md) and are binding unless the user explicitly
instructs otherwise.

## 1. Start of Work

1. Inspect the repository, git status, existing source/docs/config, and project instructions before
   changing anything.
2. Preserve valid existing work and unrelated user changes; never delete files without justified
   reason; never overwrite unrelated work.
3. Read the relevant docs before implementation:
   - [`docs/README.md`](docs/README.md) (normative rules and conflict resolution)
   - [`docs/product/scope.md`](docs/product/scope.md) and requirements
   - architecture/security/specifications for the subsystem
   - [`docs/roadmap/implementation-plan.md`](docs/roadmap/implementation-plan.md),
     [`docs/roadmap/acceptance-criteria.md`](docs/roadmap/acceptance-criteria.md), and
     [`docs/roadmap/progress.md`](docs/roadmap/progress.md)
   - [`docs/development/coding-standards.md`](docs/development/coding-standards.md) and
     [`docs/development/testing.md`](docs/development/testing.md)
4. Check the environment (Rust/Node/pnpm/git/platform tools) and install missing prerequisites as
   documented in [`docs/development/setup.md`](docs/development/setup.md). Do not assume tools are
   present.

## 2. Execution Rules

- Execute in milestone order (G0 → G15) using the task breakdown in
  [`docs/roadmap/implementation-plan.md`](docs/roadmap/implementation-plan.md). Respect
  dependencies; prefer small vertical slices that leave the tree working.
- Complete the smallest solution satisfying documented requirements and security constraints; do
  not add unrequested scope or premature abstraction.
- For each task: implement, add/update tests, run relevant validation, fix failures, update docs,
  update progress tracker, create an atomic commit, then continue unless blocked.
- Do not stop after each task/milestone unless a genuine blocker needs human input. Do not
  repeatedly ask whether to continue.
- When blocked: document the blocker, identify affected requirements, use mocks/fixtures where
  safe, continue independent tasks, and ask for human input only when truly necessary.
- Never invent credentials, tokens, test results, benchmark numbers, external service behavior, or
  completed implementations. Never claim success without verification.
- Do not silently push to remote repositories, publish packages, or deploy unless explicitly
  authorized. Do not rewrite history or force-push.
- Respect scope: defer non-MUST/future items unless required; record assumptions/decisions.

## 3. Security and Secrets

- Treat credentials, private keys, passphrases, tokens, vault plaintext, and terminal content as
  sensitive: never commit, log, or place them in errors/tests/fixtures (use generated throwaway
  fixtures).
- Enforce security invariants in the core, not only UI: host-key verification before auth, vault
  encryption, default-deny permissions, IPC/web auth/Origin/CSRF/CSP, input bounds, secret
  redaction.
- Validate all untrusted input (network, files, IPC, terminal bytes, workspace/theme/extension
  JSON, remote/sync data) with size/depth bounds and no panics.
- Any change touching vault crypto, SSH auth/host keys, session ownership/stream, IPC/web security,
  sync merge/conflicts, extensions, or nxa requires focused security tests and docs updates.
- Do not embed third-party proprietary assets or copy code from other SSH clients; preserve MIT
  license and verify dependency licenses.

## 4. Engineering Standards

- Code, comments, identifiers, commit messages, and docs in English.
- Follow [`docs/development/coding-standards.md`](docs/development/coding-standards.md): rustfmt,
  clippy `-D warnings`, strict TS, no `unwrap()` in production paths, bounded async channels,
  no blocking on async runtime, typed errors, secret-safe logging.
- Follow [`docs/development/testing.md`](docs/development/testing.md): hermetic tests, fixtures for
  SSH/providers, regression tests for bugs/security fixes, no skipped tests to fake green CI.
- Update normative specs/ADRs before or with behavior changes; fix doc conflicts as defects.
- Keep documentation honest: document limitations and unverified items; do not overstate
  compatibility, performance, or security.

## 5. Git Hygiene

- Small commits, one per atomic task, conventional format (`feat(ssh): ...`, `fix(vault): ...`,
  `docs(...): ...`, `test(...): ...`).
- Before committing: review diff, run relevant checks, confirm no secrets/artifacts/unrelated
  edits, update [`docs/roadmap/progress.md`](docs/roadmap/progress.md) and task status.
- Do not commit build outputs, local vaults/databases, private keys, `.env` secrets, or large
  generated files.

## 6. Current Baseline

Repository contains documentation and `LICENSE` only; Rust is not installed in the observed
environment. The next recommended task is G0-T05 (toolchain/Cargo workspace) after reading
[`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) and
[`docs/roadmap/progress.md`](docs/roadmap/progress.md). Documentation lives under `docs/`; root
governance files complete the documentation baseline.
