# Supply-Chain Security

## 1. Scope

Covers Rust crates, npm packages, GitHub Actions/workflows, container images/fixtures used in
tests, release artifacts, and license compliance. Goal: reduce risk of malicious or compromised
dependencies and make builds reproducible and auditable.

## 2. Dependency Governance

- Every new dependency requires:
  - justification in the PR/commit (what it replaces, why mature/custom code is avoided);
  - license verification compatible with MIT;
  - maintenance/security check (release activity, issue responsiveness, security policy);
  - platform/native library review;
  - duplicate/overlap review against existing dependencies.
- Prefer well-maintained crates with minimal transitive trees; avoid unmaintained or abandoned
  crates unless isolated and justified.
- Pin versions in `Cargo.toml`/`package.json` with committed lockfiles (`Cargo.lock`,
  `pnpm-lock.yaml`). CI uses locked installs (`cargo --locked`, `pnpm install --frozen-lockfile`).
- Frontend lockfile is the only package manager lockfile (pnpm).
- No git dependencies without a pinned commit and recorded rationale; no path dependencies outside
  the workspace except intentional local workspace crates.

## 3. Automated Checks

Rust:

- `cargo fmt --check`, `cargo clippy -- -D warnings` (with justified documented lint allowances).
- `cargo nextest`/`cargo test`.
- `cargo audit` for known advisories (RustSec).
- `cargo deny check` configured for:
  - license allowlist (MIT, Apache-2.0, BSD-2/3, ISC, Zlib, Unicode-3.0, MPL-2.0 with review);
  - disallowed licenses (GPL/AGPL/LGPL/SSPL/BUSL/unknown) failing CI unless an explicit approved
    exception exists;
  - advisories and yanked crates;
  - duplicate versions warnings reviewed;
  - unknown registries/git sources denied.

Frontend:

- TypeScript typecheck, ESLint/format check, Vitest, production build.
- `pnpm audit` (or equivalent) for advisories; license check for new packages.
- Lockfile integrity (`--frozen-lockfile`).

CI infrastructure:

- GitHub Actions pinned to full commit SHAs (with version comment), not floating tags.
- Workflow permissions minimized (`contents: read` default; release permissions only in release
  workflow with protected environment/manual approval).
- No repository secrets exposed to pull requests from forks; use `pull_request` not
  `pull_request_target` with untrusted checkout.
- Third-party actions minimized and reviewed.
- Cache keys do not allow poisoning across trust boundaries; caches on PRs are not written from
  untrusted branches into release jobs.
- Build logs do not print secrets/tokens.

## 4. Vulnerability Monitoring and Response

- Dependabot (or equivalent) monitors Cargo, pnpm, and GitHub Actions; updates reviewed and tested
  through CI.
- Security advisories are triaged by severity and exploitability:
  - Critical/high reachable vulnerabilities: fix or mitigate promptly, document in
    `CHANGELOG`/security notes and release.
  - Unreachable/dev-only vulnerabilities documented and tracked.
- Never suppress failing security checks in CI merely to pass; use documented, time-bound
  exceptions with reason.
- Security fixes include regression tests.
- Private vulnerability reporting process documented in root `SECURITY.md`; do not publish exploit
  details before a fix/release when avoidable.

## 5. Release Integrity

- Versioned release artifacts for supported platforms; SHA-256 checksums published with artifacts.
- Code signing/notarization where platforms require it; signing keys stored in CI secrets/protected
  environment or hardware, never committed.
- Release builds from a clean, locked checkout of a tagged commit; CI build logs/artifacts retained
  per policy.
- Generate an SBOM (for example CycloneDX/SPDX) for Rust and frontend dependencies per release when
  tooling is established; document dependency licenses/notices.
- No automatic publishing from pull requests or unreviewed branches; publishing requires explicit
  release workflow approval.
- Source archives and license notices included as required by dependency licenses.

## 6. Build and Test Environment

- OpenSSH integration test containers/images pinned by digest (when containerized) and built from
  reviewed Dockerfiles/scripts; fixtures use generated test keys only.
- No real user credentials, private keys, API tokens, or production data in tests, fixtures,
  examples, logs, or commits.
- Test fixtures generating keys use deterministic/test seeds only in test code and are clearly
  marked non-production.
- Local development instructions warn against committing local vault files, keys, `.env`, or OAuth
  tokens; `.gitignore` covers build artifacts, secrets, agent state, databases, and vaults.

## 7. Secrets Management in Development and CI

- Never commit private keys, passwords, OAuth client secrets, tokens, or local vault files.
- OAuth native apps must not embed confidential client secrets in distributed binaries; use PKCE
  and public client IDs or user-supplied client IDs where required.
- CI secrets (signing keys, registry tokens) are scoped to protected release environments with
  manual approval where possible.
- Secret scanning in CI/pre-commit (for example gitleaks or equivalent) once tooling is set up;
  findings treated as incidents.
- Test provider adapters use local mock servers/fixtures; no live external service credentials in
  normal CI.

## 8. Repository and Source Integrity

- Protected main branch (when repository hosting allows), reviewed changes, no force pushes to
  shared branches.
- Commit history is not rewritten; signed commits/tags may be introduced where practical and
  documented.
- Generated lockfiles reviewed in diffs for unexpected package/source changes.

## 9. License Compliance

- Project license: MIT (existing repository `LICENSE`, Copyright 2026 Lam K.). Preserve it.
- Dependencies must be compatible with MIT distribution. Record third-party notices for licenses
  requiring attribution/notice reproduction.
- `cargo deny` allowlist and frontend license check enforce policy; exceptions require ADR/legal
  review.
- Do not copy code from incompatible-license projects; attributions must be accurate.

## 10. Current Status and Pending Work

No dependency manifests, lockfiles, CI workflows, or SBOM generation exist in the repository yet.
These checks are established in G0 scaffolding and enforced from the first dependency addition
onward. Until then, readiness is documented in [../roadmap/progress.md](../roadmap/progress.md).
