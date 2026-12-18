# Milestones

## 1. How to Read This Document

Milestones follow the sequence in `docs/MASTER_PLAN.md` §34. Dependencies are directional:
later milestones may start exploratory work only after their required predecessor tasks are
complete. Every milestone exits only when all its task acceptance criteria and the exit criteria
below are verified by tests or recorded evidence; a feature being coded is not completion.

- Task-level breakdown and status: [implementation-plan.md](implementation-plan.md)
- Measurable feature/quality criteria: [acceptance-criteria.md](acceptance-criteria.md)
- Current status: [progress.md](progress.md)
- Scope boundaries: [../product/scope.md](../product/scope.md)

## 2. Milestone Summary

| Milestone | Theme | Depends on | Primary docs |
| --- | --- | --- | --- |
| G0 | Foundation | — | All docs; setup/CI |
| G1 | SSH core and CLI | G0 | architecture/ssh-engine.md, security/host-verification.md |
| G2 | Local vault and persistence | G0, G1 (host/identity integration) | architecture/vault.md, specifications/vault-format.md, data-model.md |
| G3 | Session manager and daemon | G1, G2 | architecture/session-management.md, ipc.md, specifications/terminal-stream.md |
| G4 | TUI | G3 | design/tui.md |
| G5 | Web and desktop foundation | G3 | design/web-ui.md, desktop-ui.md, security/web-security.md |
| G6 | Customizable workspace | G5 | specifications/workspace-format.md, design/customization.md |
| G7 | SFTP and advanced SSH | G1–G5 | architecture/ssh-engine.md, design/desktop-ui.md |
| G8 | Synchronization foundation | G2, G5/G6 | specifications/sync-protocol.md, sync-provider-api.md, architecture/synchronization.md |
| G9 | Additional storage providers | G8 | specifications/sync-provider-api.md |
| G10 | Productivity features | G4–G8 | product/requirements.md §7 |
| G11 | Extension system | G3, G5, G8/G10 as relevant | architecture/extension-system.md, security/extension-security.md |
| G12 | nxa integration | G11 | architecture/nxa-integration.md |
| G13 | Security and reliability | G0–G12 (continuous) | security/*, development/testing.md |
| G14 | Cross-platform packaging | G3–G11 (usable app) | development/release.md, architecture/cross-platform.md |
| G15 | Public beta preparation | G13, G14 | product/scope.md, development/testing.md |

## 3. Milestone Definitions

### G0 — Foundation

**Objective:** Establish a reproducible, tested workspace and the documentation/architecture
baseline.

**Deliverables:** repository inspection record; pinned Rust/Node/pnpm toolchains; Cargo workspace
with core crate boundaries and shared error/ID types; frontend workspace with Vite/React/TS and
Tailwind/design tokens; CI foundation (fmt/clippy/test/typecheck/lint/build/audits); test
infrastructure (temp `MESSH_HOME`, fixture SSH harness skeleton, frontend test runner + Playwright
setup); documentation baseline including specs, threat model, ADRs.

**Exit criteria:**

- Clean checkout builds with documented commands on at least macOS ARM64 and Linux x86_64 CI (and
  Windows build if runner available; otherwise tracked as G14 risk).
- CI enforces formatting, clippy warnings-as-errors, unit test smoke, frontend typecheck/lint/
  test/build, and dependency audit steps with no global suppressions.
- Core crate dependency direction matches architecture; no UI framework dependency in core.
- All documentation files in `docs/` exist, are internally consistent, and every specification has
  at least a schema/version statement and test plan.
- `LICENSE` preserved; dependency license audit initial pass recorded.

### G1 — SSH Core and CLI

**Objective:** Securely connect to a real SSH server through the CLI.

**Deliverables:** SSH backend abstraction; native russh backend; host verification (TOFU,
known_hosts import/hash support, mismatch rejection); password/key/encrypted key/agent/PKI auth
hooks as specified; interactive shell with PTY resize; non-interactive command execution with
cancellation/timeouts; basic host/identity management commands; local SSH fixture integration
tests.

**Exit criteria:**

- CLI can add a host, connect with key or password to a local fixture server, get an interactive
  shell, resize, exit, and run a non-interactive command with correct exit status.
- Unknown host requires explicit trust with full SHA-256 fingerprint; changed host key fails before
  authentication (fixture assertion) and requires explicit audited replacement.
- Type-stable errors cover auth/network/protocol/host-verification/timeouts; no secret in logs or
  errors (fixture secret scan passes).
- Cancellation/shutdown cleans up sessions and child processes; integration tests pass without
  external network.

### G2 — Local Vault and Persistence

**Objective:** Store and reuse credentials securely without plaintext credential persistence.

**Deliverables:** SQLite store with SQLx migrations/repositories; vault envelope and record
encryption per [vault-format.md](../specifications/vault-format.md); Argon2id unlock; identities
with encrypted secrets; key import (OpenSSH/PEM/PKCS#8 as specified); vault lock/unlock/auto-lock;
backup/restore; recovery key; password change and key rotation; security tests.

**Exit criteria:**

- Fresh DB created via migrations; migration rollback/refusal tests pass; repositories cover
  hosts/identities/groups/tags/settings.
- Vault create/unlock/lock; wrong password fails safely; tamper tests (ciphertext/nonce/AAD/header)
  are rejected; no plaintext credential fixtures appear in DB, WAL, logs, or error strings.
- Password change and key rotation succeed; simulated crash and rollback paths tested;
  backup/restore round-trips with wrong-pass/tamper failures.
- CLI uses vault identities to authenticate to fixture SSH server; lock state blocks secret use.

### G3 — Session Manager and Daemon

**Objective:** Provide daemon-managed persistent sessions attachable by multiple authorized
clients.

**Deliverables:** daemon lifecycle/single-instance/locking; local IPC server and typed client
(UDS/Pipe + token, peer checks); session manager state machine; PTY and SSH channels; terminal
stream protocol with sequencing, retention, replay/gap, ownership, credit flow control, resize
bounds; event protocol with resync; request size limits/rate limits; CLI session commands.

**Exit criteria:**

- Multiple authorized clients attach/detach to a daemon session without terminating it when any
  frontend closes; unauthorized peer/token rejected; socket/dir permissions enforced.
- Terminal stream tests: attach cursor from 0 and later, replay/gap, ownership claim/takeover,
  non-owner input/resize rejected, credit stop/resume, slow consumer disconnect, bounded memory.
- Daemon restart marks sessions lost cleanly; no zombie PTYs/tasks; stale socket and lock handling
  tested.
- Event protocol reconnect/resync and malformed-frame rejection tested.

### G4 — TUI

**Objective:** A usable daily-driver TUI for ordinary SSH workflows.

**Deliverables:** Ratatui/Crossterm application shell; host browser/search/groups; host editor;
connection dialogs; vt100/tui-term terminal panes; tabs/splits; keybinding model with leader;
command palette; session manager; vault workflows; themes (app/terminal); status bar; basic sync
status view hooks; panic/terminal restore safety.

**Exit criteria:**

- 80×24 and larger layouts usable; resize handled; terminal restored on normal exit, error, and
  panic-hook test.
- Daily flows tested with fixture daemon: add host, connect, type/read output, split/tab, switch,
  detach/quit leaving session alive, reattach.
- Vault create/unlock/lock and host-key prompt usable keyboard-only; no mouse required.
- Leader prefix/double-leader routing and non-terminal focus tests pass; CJK widths rendered per
  emulator capability; no color-only status indicators.

### G5 — Web and Desktop Foundation

**Objective:** Shared React frontend plus Tauri desktop app for hosts and secure sessions.

**Deliverables:** React/Vite/TS app; API client (auth, CSRF, errors, reconnection); xterm.js
integration on terminal stream with fit/search/input ownership/observer UI; host management UI;
session manager UI; vault onboarding/unlock UI; command palette; Tauri 2 shell with minimal
allowlisted commands and native lifecycle (no session termination on window close); loopback web
server integration; frontend unit/component/e2e tests.

**Exit criteria:**

- Users can complete onboarding, add/edit hosts, connect, interact with terminal, resize, copy/
  paste, see host-key prompts, and manage sessions through both browser and desktop using fixture
  SSH.
- Web auth bootstrap single-use/expiry, HttpOnly cookie, Origin/Host/CSRF/CSP protections verified
  by tests; no secrets in browser storage (scan).
- Tauri capabilities are minimal; no unrestricted shell/fs command exposed; webview navigations/
  external links restricted.
- Playwright e2e and component tests pass for core flows; accessibility checks for baseline
  screens pass.

### G6 — Customizable Workspace

**Objective:** Portable workspace layouts, themes, and shortcuts.

**Deliverables:** workspace tree model/store/API; Dockview adapter (not persisted directly);
panels (host browser, terminal, SFTP placeholder, file editor placeholder, transfer queue,
snippets, connection info, session manager, logs, sync status, extension/nxa placeholders);
workspace save/activate/import/export/duplicate/delete; panel restoration placeholders; theme
engine with built-in dark/light app+terminal themes and validation; theme import/export; density/
font/sidebar/status-bar settings; keybinding editor with conflict detection.

**Exit criteria:**

- Complex nested split/tab workspace round-trips through model/API/export/import and Dockview
  conversion tests; invalid layouts rejected with precise errors; unknown panel types/extension
  panels restore as unavailable placeholders.
- After daemon/app restart terminal panels show disconnected placeholders and do not auto-connect
  by default; opt-in auto-connect tested.
- Built-in themes meet contrast tests; imported themes validated (no script/CSS/external fetch);
  terminal palette applies live without restarting sessions.
- Shortcut remapping/conflict handling tested; responsive collapse does not overwrite saved
  layouts unless explicitly saved.

### G7 — SFTP and Advanced SSH

**Objective:** File management and common SSH forwarding workflows.

**Deliverables:** SFTP operations over a session channel (list/stat/mkdir/rename/delete/chmod/
symlink safety, upload/download with progress/cancel/atomic replace/preconditions); dual-pane and
transfer queue UI/TUI basic; remote file editor with conflict detection; port forwarding local/
remote/dynamic with loopback bind defaults, allowed-bind config, conflict reporting, status UI;
jump hosts (ProxyJump) with verification per host; SSH agent forwarding opt-in with warning;
known command-line restrictions; any approved advanced auth (certificates/ProxyCommand) per
requirements.

**Exit criteria:**

- SFTP integration tests against fixture server cover traversal/symlink escapes, interrupted
  transfers, atomic replace, precondition conflict and delete/rename semantics.
- Transfer queue continues in daemon; cancellation leaves clean state; progress events throttled.
- Forwarding tests verify loopback-only default remote binds, explicit allowed bind override,
  port conflict error/status, cleanup on session termination.
- Jump host chain resolves and verifies every host key; agent forwarding is disabled by default and
  requires explicit opt-in with warning; tests cover it.
- Remote editor never silently overwrites conflicts; diff/reload/overwrite choices tested.

### G8 — Synchronization Foundation

**Objective:** Encrypted user-owned sync protocol with local folder and GitHub Gist providers.

**Deliverables:** sync envelope/serialization/encryption per sync protocol; object revisions/
parents/manifests/per-device heads/generations/tombstones; sync engine health→pull→merge→push;
three-way merge and conflict records with preservation rules; rollback detection checkpoint;
garbage collection/retention; device enrollment package (expiry/single use); provider interface
and registry; local-folder adapter; GitHub Gist adapter (auth/token storage, rate limits, chunking,
conservative concurrency documented); sync status/conflicts/setup UI/TUI/CLI; sync tests and
fake fault provider.

**Exit criteria:**

- Multi-device scenarios (offline edits, edit/delete, delete/delete, key/host conflicts preserved,
  interrupted upload/download/head writes, corrupted remote object, rollback detection existing vs
  new device, provider migration) pass against fault-injection and local-folder providers.
- Remote storage scan asserts no plaintext hostnames/usernames/keys/passwords/tokens in provider
  content or keys.
- Gist adapter tests use a mock API and document verified behavior/limitations; token never
  logged/persisted outside vault; rate-limit/retry/backoff behavior tested.
- Conflict UI shows both versions and resolution options; key/host conflicts cannot be
  auto-resolved; deletion of device does not claim remote key revocation (documented).

### G9 — Additional Storage Providers

**Objective:** Google Drive and WebDAV adapters built on the provider API.

**Deliverables:** Google Drive adapter with OAuth authorization code + PKCE native flow (minimal
scope, loopback callback, PKCE/state/refresh; no embedded client secret; consent/verification and
distribution docs); WebDAV adapter (HTTPS required by default, auth options, capability probing,
ETag/precondition use where supported); contract tests (mock HTTP/OAuth server); capability matrix
updates from measured behavior; provider fixture documentation; setup UI/CLI flows.

**Exit criteria:**

- Each adapter passes the provider contract suite against local mock servers, including auth
  expiry/refresh, rate limits, interrupted writes, oversized responses, malformed remote data,
  path traversal, and cross-origin redirect credential safety.
- OAuth flows tested with mock authorization server: PKCE verifier/challenge, state validation,
  single-use code, timeout, token stored only in vault; no client secret in binaries/config.
- Capabilities documented from verified behavior (no claimed CAS/atomicity without evidence);
  known limitations updated.
- Manual/live-service test checklist documented; no live service calls in normal CI.

### G10 — Productivity Features

**Objective:** Snippets and everyday efficiency features.

**Deliverables:** snippets CRUD, parameter substitution preview, groups/tags/search/favorites,
insert vs execute distinction, execution confirmation, import/export inert validation; recent
connections/history privacy controls; quick connect/CLI ergonomics; export of non-sensitive
configuration; any additional productivity items explicitly listed in requirements/matrix (for
example command palette extensions, quick host switcher) with scope checks.

**Exit criteria:**

- Snippet parameter validation/preview tests; destructive/imported snippet execution requires
  confirmation; synced/imported snippets never auto-execute.
- Inserted vs executed snippet tests on fixture terminal; output handling bounded.
- Non-sensitive export/import round-trip validated and excludes secrets/session data.
- Requirement traceability table updated with evidence.

### G11 — Extension System

**Objective:** External extensions using authorized capabilities without unrestricted core/credential
access.

**Deliverables:** declarative manifest/versioning/IDs; lifecycle manager (install local package
digest-checked, enable/disable/uninstall, crash isolation, restart limits); out-of-process
extension host with isolated OS permissions and JSON-RPC/stdio handshake/versioning; default-deny
permission model (capability×scope×expiry, explicit autonomous grant, revocation, approval UI);
scoped event/API per [extension-api.md](../specifications/extension-api.md); constrained
declarative UI protocol rendered by trusted shell; resource limits; audit log; test extension and
protocol fuzz/malformed tests; extension security tests.

**Exit criteria:**

- Extension cannot access secrets, unrestricted filesystem/shell/network, or core DB; capability
  enforcement tests cover every method and event and default deny.
- Malformed/oversized/flooding/crashing/hanging extension behavior is contained; host restarts
  bounded; approvals expire and denials enforced.
- Install rejects invalid manifest/traversal/digest mismatch; no auto-update; installed extensions
  are inert until enabled with explicit grants.
- UI component whitelist rejects arbitrary markup/handlers; actions scoped to extension grants.
- Prompt-injection fixtures (remote content requesting permissions/commands) cannot alter grants,
  approvals, or execute commands.

### G12 — nxa Integration

**Objective:** Integrate with actual nxa interfaces without granting raw SSH credentials.

**Deliverables:** inspection record of available nxa interfaces/versions (or documented absence);
compatible adapter/contract; assistant panel and scoped host/session context; authorized remote
inspection (read-only metrics/logs/status within grants); command proposal/approval/execution;
audit records; cancellation/timeouts; mock integration when real interfaces unavailable; tests and
limitations.

**Exit criteria:**

- If interfaces exist: nxa performs authorized inspection and approved remote commands through
  messh tools/API without receiving private keys/passwords; cancellations and timeouts tested.
- If interfaces are unavailable: adapter contract + mock nxa integration tests complete; blocker
  and integration steps documented in progress/known limitations; standalone SSH client functions
  without nxa.
- Remote output treated as untrusted prompt-injection content; cannot grant permissions or bypass
  approvals (fixture tests).
- Every nxa sensitive action is audited and requires user approval per policy; no autonomous
  secrets access.

### G13 — Security and Reliability

**Objective:** Independent verification of security properties and reliability under stress.

**Deliverables:** threat model review/update; dependency/vulnerability audit; vault security
review/tests; sync recovery tests; web/IPC security tests; extension security tests; terminal
compatibility/escape-safety tests; resource leak/long-running session tests; performance
measurements/baselines with recorded environment/method; fuzzing/property tests for parsers;
incident/security reporting process checked.

**Exit criteria:**

- No unresolved critical/high findings without documented mitigation/acceptance; all security test
  suites pass; secrets scan clean.
- Long-running sessions (idle and active) show bounded stable memory/fd counts; daemon survives
  frontend churn/error storms; cleanup verified.
- Performance measurements recorded honestly against methodology; regressions investigated; no
  invented numbers.
- Backup/restore/sync recovery drills documented with steps and results.

### G14 — Cross-Platform Packaging

**Objective:** Installable builds on macOS, Linux, and Windows.

**Deliverables:** Tauri desktop bundles; CLI/TUI/daemon archives; platform-specific integration
(native dialogs, file drop, keychain, window lifecycle); CI build matrix; install/upgrade docs;
checksums; signing documentation and configuration where credentials exist; upgrade/migration
tests from prior artifacts.

**Exit criteria:**

- Artifacts build and install on each required platform (macOS ARM64, Linux x86_64, Windows
  x86_64); smoke tests (install, vault create/unlock, fixture connect, TUI/web/desktop launch)
  recorded on clean environments.
- Upgrade test from a prior packaged build to current passes; migration/backup behavior verified.
- Checksums published; signing/notarization status accurately documented (unsigned builds clearly
  labeled); no secrets committed; package metadata/license/third-party notices present.
- Platform assumptions documented; unsupported platforms not claimed.

### G15 — Public Beta Preparation

**Objective:** Complete user/developer documentation and beta release readiness.

**Deliverables:** user docs (install, quick start, hosts/vault, TUI/web/desktop, sync providers
setup and limitations, workspaces/themes, shortcuts, extensions, nxa if available, troubleshooting/
FAQ); developer docs final; known limitations; release notes; security reporting process;
example configurations; screenshots/demo workflows; repository cleanup; final acceptance test;
beta release preparation (draft artifacts/notes).

**Exit criteria:**

- Every requirement in product requirements/feature matrix marked implemented or explicitly
  deferred in known limitations with traceability.
- All beta definition items in `docs/MASTER_PLAN.md` §43 verified by manual or automated evidence
  (install, no account, hosts/keys, auth/verification, sessions, TUI/web/desktop, customization,
  SFTP, forwarding, encrypted sync + restore on another device, sync failure recovery, extensions
  with permissions).
- Documentation reviewed for accuracy against actual behavior; no unverified claims; demo
  workflow reproducible using fixtures.
- Release artifacts/checksums/notes ready; human authorization steps identified; no critical
  known security/data-loss issue open.

## 4. Cross-Milestone Risk Register

| Risk | Impact | Mitigation | Trigger/Review |
| --- | --- | --- | --- |
| Vault crypto flaws or format defects | Critical credential loss | Spec-first design, fixture/vector/tamper tests, independent review, key rotation/backup, crash-safe rotation journal | Every vault change; G2/G13 |
| Sync merge/conflict data loss | Critical credential loss | Conservative merge, preserve conflicts, immutable objects, fault-injection tests, no auto-resolve keys/hosts, rollback detection | Every sync change; G8/G13 |
| SSH/terminal security (host key, escapes, parser) | High compromise/escape | Verify before auth, escape fixtures/fuzz, no OSC52 default, bounded parsers, deny-by-default | G1/G3/G7/G13 |
| Web/IPC auth bypass (CSRF/Origin/DNS rebinding/local peers) | High unauthorized access | Automated security tests, strict CSP/Origin/Host, loopback-only default, token/session expiry | Every API change; G5/G13 |
| Extension/nxa privilege escalation or prompt injection | High | Out-of-process host, default-deny grants, approvals outside extension UI, fuzz tests, injection fixtures | G11/G12/G13 |
| Provider API limitations (no CAS/atomic replace, rate limits) | Medium data recovery issues | Per-device heads + immutable objects design, honest capability flags, contract tests, backoff, documented limitations | G8/G9 |
| OAuth provider policy/consent requirements (Drive) | Medium feature availability | PKCE native flow, minimal scope, no embedded secret, document registration/verification; provider optional | G9/G15 |
| Performance/backpressure with large output/transfers | High resource exhaustion | Bounded buffers/queues, credit flow control, slow-consumer disconnect, measurements/leak tests | G3/G13 |
| Cross-platform build/keychain/Tauri differences | Medium schedule/feature gaps | CI matrix early, platform isolation interfaces, document support only after CI passes, test fixtures per OS | G0/G14 |
| Dependency supply chain/maintenance (russh, Tauri, xterm.js, etc.) | High security/maintenance | Pin lockfiles, audits/deny, minimize/no unnecessary deps, monitor advisories, document migration path | Continuous; G13 |
| Linux/macOS/Windows packaging without signing credentials | Medium trust/usability | Document unsigned status, provide checksums, prepare signing config, require explicit authorization for publishing | G14/G15 |
| nxa external interface unavailable/changing | Medium feature gap | Adapter contract + mock integration; standalone SSH remains fully functional; document blocker (resolved per plan) | G12 |
| Scope creep / solo-maintainer capacity | High schedule quality | Scope control rules, milestone order, small tasks, defer non-MUST items, update progress/risks honestly | Continuous |
| Documentation drift/unverified claims | Medium quality/trust | Update docs per change, traceability matrix, review docs at milestone exit, record evidence not claims | Continuous; G15 |
