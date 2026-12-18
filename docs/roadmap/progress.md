# Progress Tracker

## 1. Snapshot

- **Current state:** documentation baseline complete (`docs/` plus root governance files); no
  application code exists.
- **Completed milestones:** none (G0 partially complete: documentation tasks only).
- **In progress:** none.
- **Tests run:** none — there is no test suite or build yet. No test results are claimed.
- **Last verification:** documentation files written; workspace-format consistency edits applied;
  broken-link scan over `docs/` and root docs returned zero broken links; required-file existence
  check passed for all docs plus root governance files; documentation baseline committed on `main`
  (`docs: complete G0 documentation baseline`) after the initial commit.

## 2. Completed Tasks (with evidence)

| Task | Status | Evidence |
| --- | --- | --- |
| G0-T01 Repository/environment inspection | Done (docs baseline) | Observed macOS ARM64; Node v22.14.0; pnpm 10.12.4; git 2.50.1; sqlite3 3.51.0; Rust/cargo absent; repo had only `LICENSE` and `docs/MASTER_PLAN.md` |
| G0-T02 Product docs | Done | `docs/product/vision.md`, `requirements.md`, `feature-matrix.md`, `user-personas.md`, `user-workflows.md`, `scope.md` |
| G0-T03 Architecture + security docs | Done | All files in `docs/architecture/` (14) and `docs/security/` (8) |
| G0-T04 Specifications + design + development docs | Done | `docs/specifications/` (10 incl. `sync-provider-api.md`), `docs/design/` (7), `docs/development/` (6) |
| G0-T11 ADR baseline | Done | `docs/adr/README.md` and ADR files 0001–0010 |
| G0-T10 Root governance files | Done (docs baseline) | `README.md`, `AGENTS.md`, `PROJECT_CONTEXT.md`, `ROADMAP.md`, `CHANGELOG.md`, `SECURITY.md`, `CONTRIBUTING.md`, `.gitignore` |
| Roadmap docs | Done | `docs/roadmap/milestones.md`, `implementation-plan.md`, `acceptance-criteria.md`, `known-limitations.md`, `progress.md` |

Documentation-only completion does not satisfy G0 exit criteria until workspaces, CI, test
infrastructure, and root files exist.

## 3. Pending Tasks (Next Eligible Order)

1. **G0-T05** Pin toolchains (`rust-toolchain.toml`, `.nvmrc`/packageManager) and create Cargo
   workspace crate skeletons matching architecture component boundaries. Blocker to clear first:
   install Rust stable via rustup in the development environment.
2. **G0-T06** Shared types/errors/IDs crate and boundary checks.
3. **G0-T07** Frontend workspace scaffold with React/Vite/TS, Tailwind design tokens, Vitest.
4. **G0-T08 / G0-T09** CI foundation and hermetic test infrastructure (temp `MESSH_HOME`, SSH
   fixture harness skeleton, Playwright).
5. Then G1 per [implementation-plan.md](implementation-plan.md).

Full task list with statuses: [implementation-plan.md](implementation-plan.md).

## 4. Known Blockers and Environment Notes

- **Rust toolchain absent:** `rustc`/`cargo` not found during inspection; must be installed before
  Rust workspace tasks and CI-like local validation.
- **nxa external interfaces:** not yet inspected; G12 will first inspect and document availability.
  If unavailable, adapter contract + mock integration proceed and the limitation is recorded
  (standalone SSH client is unaffected).
- **Signing/notarization credentials and OAuth client setup:** external prerequisites for G9/G14/
  G15; work can proceed with mock/local tests and unsigned artifacts documented honestly.
- **No code/tests yet:** all implementation and performance/security evidence remains pending.

## 5. Failed Tests / Defects

- None recorded. No test suite exists at this baseline; do not interpret this section as a green
  test run.

## 6. Unresolved Decisions / Assumptions to Verify During Implementation

- GitHub Gist actual ETag/CAS/atomicity behavior and per-file limits (G8-T07; capability flags and
  limitations must be updated from measured behavior).
- Google Drive OAuth client registration/verification/distribution constraints and exact scope
  choice (`drive.appdata` vs `drive.file`) and resume/upload limits (G9-T01/T02/T04).
- Final database schema details, migration tooling ergonomics, and sync store indexing beyond the
  specification baseline (must stay consistent with `docs/specifications/data-model.md` and
  ADRs).
- Signing/notarization identity availability and whether unsigned beta artifacts are acceptable
  (G14-T07/G15-T08).
- HTTPS/TLS story for explicitly enabled remote web access (embedded vs reverse proxy) — default
  remains loopback-only; must be specified and tested before claiming remote support.
- Exact beta localization delivery (English initial; zh-Hans/zh-Hant/ja reserved).
- Accessibility certification is not pursued; known gaps must be tracked honestly.

## 7. Next Recommended Task

**G0-T05**: install Rust stable toolchain, create `rust-toolchain.toml`, and scaffold the Cargo
workspace/crate skeletons per [../architecture/component-design.md](../architecture/component-design.md)
and [../specifications/configuration.md](../specifications/configuration.md). Immediately after,
G0-T07 (frontend scaffold) and G0-T08/T09 (CI/test infra), then complete G0-T10 root files and
proceed to G1.

## 8. How to Update This File

- Update after every completed task: add evidence (tests/commands/manual checklist), change task
  status in [implementation-plan.md](implementation-plan.md), and adjust milestone status when
  exit criteria are met.
- Record failed tests, blockers, and unresolved decisions immediately; do not hide or invent
  results. Keep this file consistent with git history and actual verification output.
