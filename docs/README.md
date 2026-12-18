# messh Documentation

This directory contains the architecture, security, specification, design, development, and
roadmap documentation for **messh**, a local-first, extensible, cross-platform SSH workspace.

`docs/MASTER_PLAN.md` is the original product and engineering brief. This documentation tree
turns that brief into actionable, internally consistent specifications and implementation plans.

## Documentation Map

| Area | Location | Purpose |
| --- | --- | --- |
| Product | [product/](product/) | Vision, requirements, feature matrix, personas, workflows, scope |
| Architecture | [architecture/](architecture/) | System structure, subsystems, lifecycle, cross-platform strategy |
| Security | [security/](security/) | Threat model, credentials, encryption, host verification, web/extension/supply-chain security, recovery |
| Specifications | [specifications/](specifications/) | Normative formats and protocols: data model, config, API, events, terminal stream, vault, sync protocol, sync provider API, extension API, workspace format |
| Design | [design/](design/) | Visual language, desktop/web UI, TUI, responsive layout, customization, accessibility |
| Development | [development/](development/) | Setup, coding standards, testing, debugging, release, contribution |
| Roadmap | [roadmap/](roadmap/) | Milestones, task plan, acceptance criteria, known limitations, progress |
| ADR | [adr/](adr/) | Architecture Decision Records (index and decisions 0001–0010) |

## Reading Order

New contributors and agents should read:

1. [../AGENTS.md](../AGENTS.md) — working rules for automated contributors.
2. [../PROJECT_CONTEXT.md](../PROJECT_CONTEXT.md) — current repository state and next task.
3. [../ROADMAP.md](../ROADMAP.md) and [roadmap/progress.md](roadmap/progress.md) — current phase.
4. The relevant product, architecture, security, and specification documents for the task.

## Normative Language

- **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** follow RFC 2119 semantics.
- All documentation, source comments, identifiers, commit messages, and specifications are written
  in English.
- Time values in APIs and documentation are RFC 3339 UTC timestamps. Local SQLite tables store
  timestamps as integer Unix milliseconds.
- Identifiers are UUIDv7 strings unless a document states otherwise.
- Protocol versions are integers. A breaking change creates a new major path or version; additive
  changes are allowed within a version when old clients can ignore them safely.

## Source of Truth and Conflict Resolution

1. `docs/MASTER_PLAN.md` defines product intent and non-negotiable requirements.
2. Normative documents in `specifications/` define wire formats and behavior.
3. Architecture Decision Records in `adr/` record resolved design choices.
4. If two documents conflict, treat the conflict as a defect: fix the documents in the same change
   that resolves the implementation question, and record a new ADR when the decision is significant.
5. Security requirements in `security/` override convenience or performance when they conflict.

## Current Status

The repository currently contains documentation and the existing MIT `LICENSE` only. No Rust
workspace, frontend application, or tests exist yet. See [roadmap/progress.md](roadmap/progress.md)
for an accurate, maintained status and the next recommended task.

The documentation baseline covers the G0 documentation scope. Implementation begins with the G0
scaffolding tasks defined in [roadmap/implementation-plan.md](roadmap/implementation-plan.md).
