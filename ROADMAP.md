# Roadmap

messh is developed in milestones G0–G15 from [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md) §34:

| Milestone | Theme |
| --- | --- |
| G0 | Foundation (workspace, CI, docs, test infrastructure) |
| G1 | SSH core and CLI |
| G2 | Local vault and persistence |
| G3 | Session manager and daemon |
| G4 | TUI |
| G5 | Web and desktop foundation |
| G6 | Customizable workspace |
| G7 | SFTP and advanced SSH |
| G8 | Synchronization foundation (local folder, GitHub Gist) |
| G9 | Additional storage providers (Google Drive, WebDAV) |
| G10 | Productivity features |
| G11 | Extension system |
| G12 | nxa integration |
| G13 | Security and reliability |
| G14 | Cross-platform packaging |
| G15 | Public beta preparation |

**Current status:** documentation baseline (G0 docs) complete; no implementation code yet. See
[`docs/roadmap/progress.md`](docs/roadmap/progress.md) for evidence and next task.

Detailed documents:

- [`docs/roadmap/milestones.md`](docs/roadmap/milestones.md) — milestone objectives, deliverables,
  exit criteria, cross-milestone risk register.
- [`docs/roadmap/implementation-plan.md`](docs/roadmap/implementation-plan.md) — task breakdown
  with IDs, dependencies, security/tests/acceptance, status.
- [`docs/roadmap/acceptance-criteria.md`](docs/roadmap/acceptance-criteria.md) — measurable
  feature/security/quality criteria and verification.
- [`docs/roadmap/known-limitations.md`](docs/roadmap/known-limitations.md) — baseline, by-design
  beta, and deferred limitations.
- [`docs/roadmap/progress.md`](docs/roadmap/progress.md) — accurate completed/pending tasks,
  blockers, unresolved decisions, next task.

Beta exit requires verification of every item in `docs/MASTER_PLAN.md` §43, not merely implemented
features; stable status requires real-world reliability evidence after beta.
