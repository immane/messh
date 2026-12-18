# Contributing to messh

Thank you for your interest in messh. Full contribution rules are in
[`docs/development/contributing.md`](docs/development/contributing.md); working rules for automated
and human contributors are in [`AGENTS.md`](AGENTS.md).

## Quick Start

1. Read [`docs/README.md`](docs/README.md), [`docs/product/scope.md`](docs/product/scope.md), and
   the relevant architecture/security/specification docs for your change.
2. Set up the environment per [`docs/development/setup.md`](docs/development/setup.md) (currently
   documentation baseline; Rust/Node/pnpm setup becomes runnable with the G0 scaffolding).
3. Pick an eligible task from
   [`docs/roadmap/implementation-plan.md`](docs/roadmap/implementation-plan.md) respecting
   dependencies.
4. Implement with tests, run formatting/lint/typecheck/tests, update docs/progress, and commit with
   a conventional English message.

## Ground Rules

- Preserve existing valid work; do not rewrite history or force-push; do not commit secrets,
  private keys, real host data, generated artifacts, or local databases.
- Code, comments, commits, and documentation are in English.
- Follow [`docs/development/coding-standards.md`](docs/development/coding-standards.md): rustfmt,
  clippy warnings-as-errors, strict TypeScript, no `unwrap()` in production paths, bounded channels,
  typed errors, secret-safe logging, accessible UI.
- Tests must be hermetic (generated keys, local fixture SSH/providers, no real external services)
  per [`docs/development/testing.md`](docs/development/testing.md). Add regression tests for bug and
  security fixes; do not skip tests to fake green CI.
- Significant architectural decisions require an ADR in [`docs/adr/`](docs/adr/). Wire/persisted
  format changes update the matching specification and include migration/compatibility tests.
- Security-sensitive changes (vault crypto, SSH/host verification, session/terminal stream, IPC/web
  auth, sync merge/conflicts, extensions, nxa) require focused security tests and review.
- Never invent test results, benchmarks, or completed features. Record limitations honestly.

## Reporting Issues and Vulnerabilities

- Bugs/features: follow [`docs/development/contributing.md`](docs/development/contributing.md) §9
  and include versions, steps, expected/actual, stable error codes, and redacted logs (never
  secrets/credentials/vault files/terminal content).
- Security vulnerabilities: do **not** open a public issue with details; follow
  [`SECURITY.md`](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the MIT License (see
[`LICENSE`](LICENSE)). Verify third-party dependency/asset licenses before adding them.
