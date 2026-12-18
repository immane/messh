# Implementation Plan

## 1. How Tasks Are Tracked

- Milestones and exit criteria: [milestones.md](milestones.md).
- Status values: `Not started`, `In progress`, `Blocked`, `Done`. A task is `Done` only with
  verified evidence (tests/commands/manual checklist) recorded in [progress.md](progress.md).
- Each task card must contain: unique ID, objective, dependencies, scope, implementation
  requirements, security considerations, required tests, acceptance criteria, completion status.
  The table below is the canonical list; expanded task cards for the active task may be added to
  [progress.md](progress.md) without duplicating this plan.
- Task IDs are stable once created. Splitting a task creates new IDs with a note; never reuse IDs.
- Status as of the current documentation baseline: documentation tasks are done; implementation
  tasks are not started unless stated. The Rust toolchain is not installed in the observed
  environment (see [../development/setup.md](../development/setup.md)).

## 2. G0 — Foundation

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G0-T01 | Inspect repository, git state, toolchains; record baseline | — | Evidence recorded in setup/README docs; no secrets; no unrelated changes | Done (docs baseline) |
| G0-T02 | Product documentation (vision, requirements, feature matrix, personas, workflows, scope) | — | Internal consistency with MASTER_PLAN; measurable MUST/SHOULD requirements identified | Done |
| G0-T03 | Architecture and security documentation (architecture/*, security/*) | — | Threat model covers trust boundaries; component boundaries consistent with specs | Done |
| G0-T04 | Specifications, design, development docs, ADRs baseline | — | All files under `docs/` required structure exist; formats versioned; ADRs cover key decisions | Done |
| G0-T05 | Pin toolchains; Cargo workspace and crate skeletons | G0-T01 | Workspace builds/tests; core has no UI dependency; rustfmt/clippy config | Not started |
| G0-T06 | Shared types/errors/IDs crate; crate boundary checks | G0-T05 | Unit tests for error codes/serialization; advisory boundary test | Not started |
| G0-T07 | Frontend workspace scaffold (React/Vite/TS/Tailwind tokens, tests) | G0-T05 | Typecheck/lint/unit test/build pass; design tokens exposed | Not started |
| G0-T08 | CI foundation (fmt/clippy/test/typecheck/lint/build/audits) | G0-T05, G0-T07 | CI runs with pinned actions; no global warning suppression; required jobs documented | Not started |
| G0-T09 | Test infrastructure (temp MESSH_HOME, SSH fixture skeleton, Playwright) | G0-T05, G0-T07 | Hermetic fixture helpers start/stop; no external network | Not started |
| G0-T10 | Root governance files (README, AGENTS, PROJECT_CONTEXT, ROADMAP, CHANGELOG, SECURITY, CONTRIBUTING, .gitignore) | G0-T02..04 | Consistent with docs; no secrets/artifacts; license MIT preserved | Done (docs baseline) |
| G0-T11 | ADR baseline (see docs/adr/) | — | Decisions recorded with context/consequences | Done |

## 3. G1 — SSH Core and CLI

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G1-T01 | SSH transport abstraction and error taxonomy | G0-T05 | No russh types in public abstraction; typed errors; mock backend tests | Not started |
| G1-T02 | Native russh backend: connect, host-key capture, session/channel basics | G1-T01 | Algorithm policy, timeouts/cancellation; fixture tests | Not started |
| G1-T03 | Host verification store: TOFU, statuses, unknown/changed decisions | G1-T02, G2-T01 (store interface can be test-backed) | Strict/accept-new/ask policy; changed key rejects before auth; audit tests; fingerprint format | Not started |
| G1-T04 | known_hosts parser (plain/hashed) and import | G1-T03 | Parser bounds/fuzz fixtures; hash match tests; no plaintext host leakage in errors | Not started |
| G1-T05 | Authentication: password, private key (+passphrase), agent, keyboard-interactive hooks | G1-T02 | Secret zeroization/no logging; wrong-pass tests; cancel tests; fixture server matrix | Not started |
| G1-T06 | Interactive shell: PTY request/resize, input/output channels, clean close | G1-T05 | Non-blocking stream; resize bounds; exit/disconnect cleanup tests | Not started |
| G1-T07 | Command execution: stdout/stderr/exit status, timeout, cancellation | G1-T05 | Exit code propagation; timeout/cancel kill tests; bounded output | Not started |
| G1-T08 | CLI: host/identity/vault-independent prototype commands and config paths | G0-T05 | Arg parsing/errors/exit codes; no secrets in args/logs; help/version | Not started |
| G1-T09 | Local SSH fixture harness (containerized/local sshd, generated keys) | G0-T09 | Pinned/loopback-only fixture; temp cleanup; readiness timeout | Not started |
| G1-T10 | SSH integration/security test suite and traceability updates | G1-T02..T09 | Real fixture connect/auth/exec/host-key mismatch; no external network; requirement IDs covered | Not started |

## 4. G2 — Local Vault and Persistence

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G2-T01 | SQLite store setup, migrations framework, WAL/foreign keys, backup helpers | G0-T05 | Migration up/down tests; corruption handling; temp paths | Not started |
| G2-T02 | Repositories: settings, hosts, groups, tags, identities, known_hosts, sessions metadata | G2-T01 | CRUD/revision/tombstone unit tests; encrypted fields only | Not started |
| G2-T03 | Vault envelope/header, KDF, VMK/KEK hierarchy, record encryption per vault-format | G2-T01 | Format-version validation; bounds; AEAD/AAD implementation per spec | Not started |
| G2-T04 | Vault lifecycle: create, unlock, lock, auto-lock, wrong-password handling | G2-T03 | State machine tests; secret zeroization; no plaintext persistence | Not started |
| G2-T05 | Identity storage and key import (OpenSSH/PEM/PKCS#8 as specified) | G2-T02..04 | Bounds/parse fuzz fixtures; passphrase handling; metadata separated from secret | Not started |
| G2-T06 | Recovery key generation/verification and backup/restore archives | G2-T03..04 | Wrong passphrase/tamper/truncation tests; archive bounds; key display confirmation | Not started |
| G2-T07 | Password change and vault key rotation with crash-safe journal | G2-T03..05 | Re-encrypt all records; resume/rollback tests; recovery key invalidation | Not started |
| G2-T08 | CLI vault/identity/key commands and lock-state integration | G2-T04..05 | Password prompts masked; no secrets in history; exit codes | Not started |
| G2-T09 | SSH authentication integration using vault identities | G1-T05, G2-T05 | Fixture auth via vault; locked vault blocks secret use | Not started |
| G2-T10 | Vault security test suite: tamper, scan, rotation, recovery | G2-T03..07 | No plaintext in DB/WAL/logs/errors (fixture scan); all spec test vectors | Not started |

## 5. G3 — Session Manager and Daemon

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G3-T01 | Daemon lifecycle: single instance, locking, runtime dirs, graceful shutdown | G2-T01 | Stale socket/lock handling; signal tests; permissions 0700/0600 | Not started |
| G3-T02 | Local IPC server (UDS/pipe), peer checks, auth token, request limits | G3-T01 | Same-user enforcement; unauthorized token tests; size/rate limits | Not started |
| G3-T03 | Typed IPC client, API routing foundations, error envelope | G3-T02 | Stable codes/request ids; version header handling; unit tests | Not started |
| G3-T04 | Session manager state machine and session registry | G1-T06, G3-T01 | Valid/invalid transitions; metadata persistence; cleanup on errors | Not started |
| G3-T05 | PTY + SSH channel lifecycle in daemon; resize/close/disconnect | G1-T06, G3-T04 | Bounded resources; zombie PTY/child cleanup tests | Not started |
| G3-T06 | Terminal stream protocol: frames, sequencing, scrollback retention, replay/gap | G3-T05 | Encoding round-trip/fuzz; gap semantics; bounded memory | Not started |
| G3-T07 | Attachments, ownership, input/resize authorization, credit flow control | G3-T06 | Multi-attachment cursor tests; non-owner rejection; slow consumer disconnect; over-ack clamp | Not started |
| G3-T08 | Event protocol: sessions/status events, subscribe/resync, WebSocket/IPC limits | G3-T02, G3-T04 | Event ordering/resync tests; malformed/oversized rejection; rate limits | Not started |
| G3-T09 | CLI daemon/session commands (status/start/stop/attach/exec/list/kill) | G3-T03..T08 | Exit codes; attach/detach leaves session alive; clear errors | Not started |
| G3-T10 | Integration/security/backpressure tests for daemon and multi-client | G3-T02..T09 | Frontend close does not kill session; auth/limits; stress/cleanup evidence | Not started |

## 6. G4 — TUI

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G4-T01 | TUI shell: alternate screen/raw mode guard, panic hook, layout, status bar | G3-T09 | Terminal restore on normal/error/panic (subprocess/pty test); minimum size handling | Not started |
| G4-T02 | Host browser/search/groups/tags/favorites and host editor/connection dialog | G4-T01, G2-T08 | Keyboard navigation; validation; lock/unlock prompts; snapshot tests | Not started |
| G4-T03 | Terminal panes with vt100 rendering, scrollback/search, themes | G4-T01, G3-T06..07 | Render/width tests (CJK); escape safety; input routing; copy mode | Not started |
| G4-T04 | Tabs/splits/focus, leader keybindings, command palette, key help | G4-T03 | Double-leader literal test; focus routing tests; configurable bindings | Not started |
| G4-T05 | Session manager, attachment/observer status, detach/quit behavior | G4-T02..T03 | Attach/reattach tests; sessions survive TUI exit | Not started |
| G4-T06 | Vault workflows, sync status/basic screens, host-key and approval dialogs | G4-T02, G4-T03 | Masked inputs; Cancel/Deny defaults; recovery key confirmation; no secrets in scrollback | Not started |
| G4-T07 | Notifications/logs/settings (theme, auto-lock, host-key policy) | G4-T01, G4-T06 | Keyboard operation; error codes; no color-only status | Not started |
| G4-T08 | TUI e2e/snapshot/input tests and daily-flow documentation | G4-T02..T07 | Daily flows on fixture daemon; 80×24/100×30/160×48 snapshots; requirements trace | Not started |

## 7. G5 — Web and Desktop Foundation

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G5-T01 | Shared React app shell, state (Query/Zustand), i18n scaffolding | G0-T07 | Typecheck/lint/tests; no secrets in persistent storage; a11y baseline | Not started |
| G5-T02 | API client: bootstrap/cookie auth, CSRF header, errors, reconnect | G3-T03, G5-T01 | Auth bootstrap consume/expiry tests; no token in localStorage; error mapping | Not started |
| G5-T03 | Loopback web server: static assets, session cookie, Host/Origin/CSRF/CSP, rate limits | G3-T02 | Full web security test suite; loopback default; traversal rejection | Not started |
| G5-T04 | xterm.js terminal pane: stream render, credit acks, fit/search/copy/ownership UI | G5-T02, G3-T06..07 | Gap/observer/ownership UI tests; high-throughput performance; no HTML injection | Not started |
| G5-T05 | Host management UI (tree/search/editor/import) | G5-T01..02, G2-T02 | Validation/keyboard tests; host-key prompt flows | Not started |
| G5-T06 | Session manager UI and connect/disconnect/error banners | G5-T04, G3-T09 | Reattach/disconnected states; concurrent tabs ownership tests | Not started |
| G5-T07 | Vault onboarding/unlock/lock UI and settings basics | G5-T01..02, G2-T04..T08 | Onboarding flow tests; masked inputs; recovery-key confirmation | Not started |
| G5-T08 | Tauri shell: minimal commands/capabilities, external links, window lifecycle | G5-T01..T07 | Capability allowlist tests/review; window close keeps daemon sessions; no shell fs commands | Not started |
| G5-T09 | Desktop native integration: file dialogs/drop, keychain access, menu/tray optional | G5-T08 | Native dialog boundaries; dropped files validated; no unrestricted paths | Not started |
| G5-T10 | Frontend unit/component/Playwright e2e, accessibility and secret scans | G5-T01..T09 | Core flows browser+desktop; axe baseline; storage/log scan clean | Not started |

## 8. G6 — Customizable Workspace

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G6-T01 | Workspace model/validation/store/API per workspace-format | G5-T02, G2-T02 | Strict schema/limits; round-trip/error tests; per-type state validation | Not started |
| G6-T02 | Dockview adapter and panel registry | G6-T01 | Conversion equivalence tests; unknown-type placeholders; no Dockview fields persisted | Not started |
| G6-T03 | Panel implementations and restore semantics | G6-T02 | Disconnected placeholders/no auto-connect default; missing host/extension handling | Not started |
| G6-T04 | Workspace management UI/CLI: save/activate/import/export/duplicate/delete | G6-T01..03 | Import preview/validation errors; export excludes ephemeral/session data | Not started |
| G6-T05 | Theme engine, built-in app/terminal themes, import/export validation | G0-T07, G5-T07 | Contrast tests; no CSS/JS/external fetch; live terminal palette update | Not started |
| G6-T06 | Settings UI: density/fonts/sidebar/status bar/focus mode/auto-connect opt-in | G6-T03..T05 | Persisted/clamped settings; responsive collapse not saved automatically | Not started |
| G6-T07 | Keybinding editor/conflict detection, responsive behavior, customization tests | G6-T05..T06 | Remap/conflict tests; viewport tests; 200% zoom usability | Not started |
| G6-T08 | Workspace/theme/keybinding test suite and traceability | G6-T01..T07 | All workspace spec scenarios; theme validation; shortcut parsing | Not started |

## 9. G7 — SFTP and Advanced SSH

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G7-T01 | SFTP operations layer: list/stat/mkdir/rename/delete/chmod/symlink/upload/download | G1-T02, G3-T04 | Traversal/symlink confinement; atomic replace/precondition; bounds | Not started |
| G7-T02 | Transfer queue in daemon: progress throttling, cancel, retry, lifecycle | G7-T01 | Continues when panel closed; cancel cleanup; failure reporting | Not started |
| G7-T03 | SFTP UI (dual-pane, drag/drop, queue, confirmations) and advanced preview | G5-T01, G7-T02 | Keyboard alternatives; destructive confirm; progress tests | Not started |
| G7-T04 | Remote file editor with conflict detection/diff/reload/overwrite | G7-T01, G5-T01 | Never silent overwrite; large-file policy; save conflict tests | Not started |
| G7-T05 | Forwarding: local/remote/dynamic, loopback default, allowed-bind config, cleanup | G3-T04, G2-T02 | Bind restrictions tests; port conflict; cleanup on session close | Not started |
| G7-T06 | Forwarding UI/status/profiles and validation | G7-T05, G6-T03 | Status visibility; profile edit; error codes | Not started |
| G7-T07 | Jump hosts (ProxyJump) with per-host verification | G1-T03..T05, G7-T05 | Chain host-key verification tests; cancel/timeout; config parsing | Not started |
| G7-T08 | Agent forwarding opt-in and warning UX | G1-T05, G6-T06 | Disabled default; explicit opt-in; per-host/global config tests | Not started |
| G7-T09 | TUI basic SFTP/forwarding/editor minimal screens | G4-T08, G7-T01..T06 | Keyboard-only flows; no secrets; snapshot tests | Not started |
| G7-T10 | SFTP/forwarding integration/security tests and traceability | G7-T01..T09 | Fixture matrix incl. traversal/interruption/conflicts; requirements mapped | Not started |

## 10. G8 — Synchronization Foundation

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G8-T01 | Sync envelope/object/manifest/head serialization and encryption | G2-T03, G5-T02 | Spec conformance vectors; AAD/bounds/fuzz; no plaintext metadata in keys | Not started |
| G8-T02 | Sync state schema: checkpoints, dirty objects, conflicts, devices | G2-T01, G8-T01 | Migration tests; conflict retention; no secrets in conflict data | Not started |
| G8-T03 | Provider trait/registry and local-folder adapter | G8-T01 | Contract suite; path confinement/temp-rename; permissions | Not started |
| G8-T04 | Sync engine pull/merge: three-way merge, conflicts, known-host/key preservation | G8-T01..03 | Merge/conflict/idempotence tests; never auto-resolve keys/hosts | Not started |
| G8-T05 | Push/head protocol, GC/tombstones/retention, device enrollment package | G8-T04 | Interrupted push/head tests; enrollment expiry/single-use; GC tests | Not started |
| G8-T06 | Rollback detection/checkpoints and provider migration workflow | G8-T04..05 | Existing vs new device tests; migration verified push; documented limits | Not started |
| G8-T07 | GitHub Gist adapter: auth/token flow, upload/download, revisions, rate limits | G8-T03 | Mock API contract tests; token in vault only; capability findings documented | Not started |
| G8-T08 | Sync UI/TUI/CLI: provider setup, status, conflicts, resolution, enrollment | G8-T02, G8-T04..07 | Conflict resolution tests; explicit actions; no auto-resolve keys/hosts | Not started |
| G8-T09 | Multi-device/fault-injection tests and remote plaintext scan | G8-T01..T08 | All spec scenarios; remote content scan clean; recovery evidence recorded | Not started |

## 11. G9 — Additional Storage Providers

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G9-T01 | OAuth native flow (authorization code + PKCE, loopback, state, refresh) + mock server | G8-T03 | PKCE/state/single-use/timeout tests; no client secret; token to vault only | Not started |
| G9-T02 | Google Drive provider adapter | G9-T01, G8-T03 | Mock API contract suite; chunking/limits; resumable upload decision documented | Not started |
| G9-T03 | WebDAV provider adapter | G8-T03 | HTTPS required/localhost exception; ETag probe; mock server contract suite | Not started |
| G9-T04 | Measured capability matrix and provider docs/limitations updates | G9-T02..03 | Verified flags recorded; no unsupported guarantees claimed | Not started |
| G9-T05 | Provider setup/auth UI/CLI for Drive/WebDAV | G9-T02..03, G8-T08 | Masked inputs, browser open flow, re-auth without deleting data | Not started |
| G9-T06 | Provider contract tests/mock fixtures in CI; live-service manual checklist | G9-T01..05 | No live service calls in CI; auth/network fault coverage | Not started |
| G9-T07 | Sync provider traceability and documentation updates | G9-T01..06 | Requirements matrix entries; known limitations current | Not started |

## 12. G10 — Productivity Features

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G10-T01 | Snippets store/CRUD/parameters/groups/tags/search/import-export | G2-T02 | Bounds/validation; inert imports; tests | Not started |
| G10-T02 | Snippets UI and TUI with preview | G10-T01, G5-T01, G4-T07 | Keyboard flows; preview; no auto-execute | Not started |
| G10-T03 | Insert vs execute actions with confirmation for destructive/imported snippets | G10-T02, G5-T04 | Insert/execute tests; explicit confirmation; terminal injection boundaries | Not started |
| G10-T04 | Recent connections/history privacy controls and persistence | G2-T02, G5-T05 | Clear/disable history; no secrets stored | Not started |
| G10-T05 | Non-sensitive configuration export/import (hosts/snippets/settings) | G2-T02 | Excludes secrets/session data; round-trip tests; documented format | Not started |
| G10-T06 | Quick connect/CLI ergonomics and productivity commands | G1-T08, G3-T09 | Arg/error tests; no credential args; help docs | Not started |
| G10-T07 | Productivity tests and requirement traceability | G10-T01..06 | Requirement evidence recorded; matrix updated | Not started |

## 13. G11 — Extension System

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G11-T01 | Extension manifest/package installer: validation, IDs, digest, local install | G0-T05, G8-T02 (if sync) | Rejects traversal/oversized/invalid/digest mismatch; inert until enabled | Not started |
| G11-T02 | Out-of-process extension host: process spawn, sandboxed env, stdio JSON-RPC framing | G11-T01 | Protocol fuzz/malformed/oversized tests; no inherited secrets/env | Not started |
| G11-T03 | Lifecycle: enable/disable/uninstall, crash restart limits, timeout/flood isolation | G11-T02 | Crash/hang/flood containment tests; bounded restarts | Not started |
| G11-T04 | Permission model: default deny, capability×scope×expiry, grants/revocation, autonomous flag | G11-T03, G2-T02 | Enforcement tests per method/event; revocation immediate; expiry enforced | Not started |
| G11-T05 | Scoped API/event surface and request validation per extension-api | G11-T04, G3-T08 | No secret exposure; scope checks; audit fields; contract tests | Not started |
| G11-T06 | Constrained declarative UI protocol and trusted renderer | G11-T05, G5-T01 | Whitelist validation; no arbitrary HTML/JS/handlers; action scoping tests | Not started |
| G11-T07 | Approval UI/dialog and audit log | G11-T04, G5-T07 | Trusted-shell approvals; Deny default; expiry; audit records; injection prompts cannot bypass | Not started |
| G11-T08 | Example/test extension and developer docs | G11-T01..07 | Install/enable/test flow; docs consistent with spec | Not started |
| G11-T09 | Extension security/fuzz/prompt-injection test suite | G11-T01..08 | Malformed protocol/crash cases; default deny; no credential access | Not started |

## 14. G12 — nxa Integration

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G12-T01 | Inspect actual nxa interfaces/versions or record unavailability | G11-T08 | Findings documented with versions/contracts; no assumptions | Not started |
| G12-T02 | nxa adapter contract and mock implementation | G12-T01, G11-T05 | Mock integration tests; capabilities aligned to available interface | Not started |
| G12-T03 | Assistant panel UI/TUI with scoped host/session context | G12-T02, G11-T06 | User-selected scope; untrusted-content warning; no secret display | Not started |
| G12-T04 | Authorized remote inspection tools (scoped status/metrics/logs) | G12-T02, G11-T04 | Scoped grants enforced; bounded outputs; audit records | Not started |
| G12-T05 | Command proposal, approval flow, and remote execution | G11-T07, G12-T04 | No execution without explicit approval; exact command shown; deny/timeout tests | Not started |
| G12-T06 | Audit records, cancellation, timeouts, error handling | G12-T05 | Cancel/timeout tests; audit completeness; no raw credentials | Not started |
| G12-T07 | Integration tests incl. prompt-injection fixtures and mock nxa | G12-T02..06 | Remote content cannot grant/execute; end-to-end mock flow passes | Not started |
| G12-T08 | nxa documentation/limitations update; standalone-functionality regression check | G12-T07 | Docs reflect actual interface availability; SSH client works without nxa | Not started |

## 15. G13 — Security and Reliability

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G13-T01 | Threat model review and update; abuse-case test mapping | G0-T03 + all features | Reviewed boundaries; gaps tracked; tests linked | Not started |
| G13-T02 | Dependency/supply-chain audit: cargo audit/deny, pnpm audit, licenses, SBOM | G0-T08 | No unresolved critical/high without documented mitigation; license pass | Not started |
| G13-T03 | Vault security review and adversarial test pass | G2-T10 | Tamper/rotation/recovery findings resolved or documented | Not started |
| G13-T04 | Sync recovery/interruption drill suite | G8-T09, G9-T06 | Documented recovery results; no data loss in fault scenarios | Not started |
| G13-T05 | Web/IPC security verification (authz, Origin/Host/CSRF/CSP, peer checks) | G3-T10, G5-T10 | Automated security tests pass; findings resolved | Not started |
| G13-T06 | Extension/nxa security verification | G11-T09, G12-T07 | Default deny/escape/injection tests pass; audit verified | Not started |
| G13-T07 | Terminal compatibility/escape safety: fuzz/parser fixtures, emulator checks | G3-T06, G4-T03, G5-T04 | Fuzz/property tests; dangerous sequence restrictions proven | Not started |
| G13-T08 | Resource leak and long-running session tests | G3-T10, G7-T02 | Idle/active stability, fd/memory plateau, cleanup evidence | Not started |
| G13-T09 | Performance measurement report with environment/method/baselines | G1..G12 usable build | Recorded measurements; no invented targets; regression notes | Not started |

## 16. G14 — Cross-Platform Packaging

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G14-T01 | macOS packaging (universal/arm64/x86_64 as CI allows) | G5-T10 | App bundle builds, launches, smoke-tested; signing status documented | Not started |
| G14-T02 | Linux packaging (.deb/.rpm/AppImage as supported) | G5-T10 | Package installs/launches on clean env; dependencies documented | Not started |
| G14-T03 | Windows packaging (MSI/NSIS) | G5-T10 | Installer runs, WebView2 dependency documented, smoke-tested | Not started |
| G14-T04 | Platform-specific integration: keychain, native dialogs/file drop, window lifecycle | G5-T09, G3-T01 | Per-OS smoke tests; no secret loss; known limitations documented | Not started |
| G14-T05 | CI build/test matrix and artifact generation | G0-T08, G14-T01..03 | Pinned actions; artifacts uploaded; platforms claimed only when green | Not started |
| G14-T06 | Installation/upgrade documentation and checksums | G14-T01..05 | Accurate per-platform instructions; SHA256SUMS generated | Not started |
| G14-T07 | Signing/notarization documentation and configuration (where credentials exist) | G14-T01..06 | No secrets in repo; unsigned builds clearly labeled | Not started |
| G14-T08 | Upgrade/migration tests from prior packaged build | G14-T05 | Schema/format migration + backup verified; evidence recorded | Not started |

## 17. G15 — Public Beta Preparation

| ID | Objective / Scope | Deps | Security, Tests, Acceptance | Status |
| --- | --- | --- | --- | --- |
| G15-T01 | User documentation: install, quick start, hosts/vault, interfaces, sync setup/limits, customization, troubleshooting | G14-T06 | Tested against actual behavior; no unverified claims | Not started |
| G15-T02 | Developer documentation finalization and doc link/consistency check | G13-T09 | Build/test/setup docs accurate; broken links fixed | Not started |
| G15-T03 | Known limitations and release notes | G13, G14 | Every deferred/failed item listed with impact/workaround | Not started |
| G15-T04 | Security reporting process, SECURITY.md, disclosure handling | G0-T10, G13 | Private reporting channel documented; response expectations stated | Not started |
| G15-T05 | Examples, screenshots, reproducible demo workflows with fixtures | G14 | Demo works on clean env using fixture SSH and local-folder sync | Not started |
| G15-T06 | Repository cleanup: licenses/notices, dead code, TODOs, large/generated files | G13-T02 | License audit clean; git tree free of secrets/artifacts | Not started |
| G15-T07 | Final acceptance tests and requirement traceability audit | All | Requirement matrix all implemented or explicitly deferred with evidence | Not started |
| G15-T08 | Beta release preparation: artifacts, checksums, notes, signing status | G14-T06 | Draft artifacts/notes ready; human authorization steps identified | Not started |
| G15-T09 | Beta readiness review against MASTER_PLAN §43 | G15-T01..08 | Every beta definition item verified or limitation documented | Not started |

## 18. Dependency and Parallelism Notes

- Critical path: G0 → (G1 → G2) → G3 → G4/G5 → G6/G7 → G8 → G9 → G11/G12 → G13 → G14 → G15.
- G4 (TUI) and G5 (web/desktop) can proceed in parallel after G3 once core APIs stabilize; G7
  SFTP protocol work can start after G1/G3 while UI portions wait for G4/G5/G6.
- G8 sync engine core can start after G2 (vault/sync store) in parallel with G5/G6 frontend work;
  UI portions depend on G5/G6.
- Every task includes its own tests/security work; G13 is an independent verification pass and
  regression suite, not the first time security is considered.
- Blockers: Rust toolchain must be installed before G0-T05. nxa external interfaces are inspected
  in G12-T01; if unavailable, G12-T02/T07 mock contract is unblocked and the limitation recorded
  (the standalone SSH client must not depend on nxa).
