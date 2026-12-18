# Acceptance Criteria

## 1. How Criteria Are Verified

- Criteria are measurable and must be verified by an automated test, recorded command output, or a
  documented manual checklist with environment and result. Unverified claims are not accepted.
- Requirement IDs refer to [../product/requirements.md](../product/requirements.md); feature IDs
  refer to [../product/feature-matrix.md](../product/feature-matrix.md).
- `N/A` evidence is valid only when the item is explicitly deferred in
  [known-limitations.md](known-limitations.md) and [../product/scope.md](../product/scope.md).

## 2. Core and Architecture

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-CORE-01 | App works offline with no account and no messh server; all core features function with sync/nxa disabled (FR-PLAT-01) | E2E run with network disabled (except loopback fixture), nxa/sync unconfigured |
| AC-CORE-02 | Core Rust crates do not depend on UI frameworks or web server frameworks (FR-PLAT-02) | Cargo dependency tree/CI boundary check |
| AC-CORE-03 | Embedded one-shot mode works for every CLI command classified as embedded in API/CLI docs (FR-PLAT-03) | CLI tests with no daemon running; daemon auto-start rules documented/tested |
| AC-CORE-04 | Closing any frontend does not terminate daemon-owned sessions (FR-PLAT-04) | Multi-client integration test: close/kill client, reattach from second client |
| AC-CORE-05 | Data paths follow OS conventions and `MESSH_HOME` portable mode isolates all data (FR-PLAT-05) | Platform tests assert directory layout; portable-mode test verifies no writes outside root |

## 3. Hosts, Identities, and SSH

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-HOST-01 | Create/edit/duplicate/delete/search/list hosts and organize by groups/tags/favorites via CLI/TUI/API/UI (FR-HOST-01, 02) | Repository tests + CLI + UI e2e + TUI tests |
| AC-HOST-02 | OpenSSH config and supported private key formats import with preview; unsupported/invalid input rejected with precise errors (FR-HOST-05) | Fixture files incl. malformed/oversized; parser tests |
| AC-HOST-03 | Non-exportable credentials (hardware/agent-bound) are never exported (FR-HOST-09) | Export path tests with non-exportable fixture; generated export scanned |
| AC-HOST-04 | Identities are reusable and hosts reference identity IDs rather than duplicating secrets (FR-HOST-07) | DB inspection test; updating identity affects linked hosts |
| AC-HOST-05 | Multi-method auth ordering is honored when configured (FR-HOST-10 SHOULD) | Fixture server accepts only second method; auth order test |
| AC-SSH-01 | Native russh backend connects to fixture server with password, public key, encrypted key, agent, keyboard-interactive, and certificate/PKI where implemented (FR-SSH-02) | Fixture matrix tests; unsupported method returns clear typed error |
| AC-SSH-02 | Unknown host key prompts/stores per policy; strict and accept-new policies behave per spec; changed key fails before authentication and requires explicit audited replacement (FR-SSH-03, host-verification doc) | Fixture mismatch test asserts zero auth attempts; audit record checked |
| AC-SSH-03 | Interactive shell supports PTY, resize, UTF-8/CJK, and clean close; exec returns stdout/stderr/exit status (FR-SSH-04, 06) | Integration tests incl. CJK output, resize event, non-zero exit code |
| AC-SSH-04 | Timeouts, keepalive, cancellation, and graceful shutdown produce typed errors and leave no processes/sockets (FR-SSH-05, NFR-REL-01) | Fault-injection tests; process/fd leak assertions |
| AC-SSH-05 | Errors distinguish DNS/network/timeout/host-key/auth/agent/protocol and contain no secrets (FR-SSH-08, NFR-SEC-04) | Error mapping tests + fixture-secret log scan |

## 4. Vault and Storage

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-VAULT-01 | Vault create/unlock/lock works; Argon2id parameters within spec bounds; wrong password fails safely without partial state (FR-VAULT-01, 02) | Vault lifecycle tests with default/test KDF parameters |
| AC-VAULT-02 | AEAD tamper with nonce/ciphertext/AAD/header/schema is rejected; no plaintext secrets in DB, WAL, logs, errors, API unsolicited responses (FR-VAULT-03, NFR-SEC-04) | Tamper tests + secret-scan test across storage/logs/errors |
| AC-VAULT-03 | Password change re-wraps VMK and rotation re-encrypts all records with crash resume/rollback; recovery-key regeneration invalidates old recovery key (FR-VAULT-05, 06) | Rotation crash matrix at batch boundaries; old recovery key fails |
| AC-VAULT-04 | Backup/restore supports passphrase protection; wrong passphrase/tampered/truncated archives fail safely (FR-VAULT-07) | Archive tests incl. truncation/tamper/oversize |
| AC-VAULT-05 | Auto-lock locks vault after configured idle period and on explicit lock; locked state blocks secret use everywhere (FR-VAULT-04) | Timed/injected-clock tests; CLI/UI/TUI locked-state tests |
| AC-STORE-01 | SQLite migrations apply from every supported prior version; failures roll back; newer unknown schema refused with recovery guidance (NFR-MAINT-01, NFR-REL-02) | Migration fixture tests per released version |
| AC-STORE-02 | Corruption detection/integrity check surfaces clear error and recovery path; DB writes transactional (FR-VAULT-10, NFR-REL-02) | Corrupted-file fixture tests; transaction rollback tests |

## 5. Sessions, Terminal, SFTP, Forwarding

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-SESS-01 | Multiple authorized clients attach/detach without terminating sessions; ownership allows exactly one input owner; non-owner input/resize rejected (FR-SESS-01..04) | Multi-client integration tests incl. takeover contention |
| AC-SESS-02 | Terminal stream replay from cursor, gap notification, bounded scrollback, credit flow control, slow-consumer disconnect (FR-TERM-01..04) | Protocol tests; memory bound assertions under high output |
| AC-SESS-03 | Sessions clean up on error/cancel/daemon shutdown; daemon restart reports session loss accurately (NFR-REL-01) | Fault-injection/process tests |
| AC-TERM-01 | xterm.js (web/desktop) and vt100/TUI render ANSI/true color per theme and handle Unicode/CJK/IME; paste/input not corrupted (FR-TERM-05, NFR-A11Y-02) | Emulator fixture tests; Playwright IME/CJK input check; TUI width tests |
| AC-TERM-02 | OSC 52 clipboard and hyperlink/window escape restrictions enforced by default across frontends (security spec) | Escape fixtures in xterm.js/TUI tests; config opt-in test |
| AC-TERM-03 | Screen-reader mode toggle exposes terminal buffer accessibly without auto-announcing flood; focus order operable | Accessibility tests/manual screen reader checklist |
| AC-SFTP-01 | SFTP list/stat/mkdir/rename/delete/chmod/symlink-safe upload/download/progress/cancel/precondition work against fixture server (FR-SFTP-01..04) | SFTP integration matrix incl. traversal/symlink escapes/interruption |
| AC-SFTP-02 | Transfers continue in daemon when panel closes; cancel cleans up; progress throttled | Integration tests with panel detach |
| AC-SFTP-03 | Remote editor detects conflicts and never silently overwrites; diff/reload/overwrite choices (FR-SFTP-05) | Conflict tests with concurrent remote change |
| AC-FWD-01 | Local/remote/dynamic forwarding works; remote binds loopback by default; override requires config; conflicts reported; cleanup on session close (FR-SSH-07, forwarding spec) | Fixture connection tests; bind restriction/port conflict tests |
| AC-FWD-02 | Jump hosts verify every host key; agent forwarding disabled by default and requires explicit opt-in | ProxyJump fixture chain tests; config/default tests |

## 6. Interfaces

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-CLI-01 | CLI exposes documented host/identity/vault/session/sync/extension/command groups with stable exit codes, JSON output option, masked password prompts (FR-IFACE-01, 02) | CLI tests + snapshots of help/exit codes |
| AC-TUI-01 | TUI covers host browser/search/groups, connection/host-key dialogs, tabs/splits, command palette, session switching, status bar, themes, keybindings, vault, sync status, notifications, basic SFTP; keyboard-only (FR-IFACE-03) | TUI snapshot/e2e tests; keyboard-only checklist |
| AC-TUI-02 | Terminal restored on normal shutdown, errors, and recoverable panics; works without mouse; minimum 80×24 (FR-IFACE-04) | PTY subprocess panic/exit tests; mouse-disabled run |
| AC-WEB-01 | Shared React frontend works in browser and Tauri desktop; Tauri uses minimal allowlisted capabilities, no unrestricted shell/fs command (FR-IFACE-05, 06) | Playwright browser+desktop flows; capability/command review test |
| AC-WEB-02 | Web server binds loopback by default; remote requires explicit TLS+auth; bootstrap single-use/expiry, cookie flags, Origin/Host/CSRF/CSP, request size/rate limits enforced (NFR-SEC-01, 02) | Security test suite + header inspection |
| AC-UI-01 | UI is compact/high-density, keyboard-friendly, responsive at defined breakpoints, Signal Grid tokens, no copied assets (FR-IFACE-07) | Design token lint, viewport Playwright tests, asset provenance check |
| AC-WS-01 | Workspaces (tabs/splits/panels) persist in versioned model, round-trip export/import, unknown panels become placeholders, no auto-connect by default (FR-WORKSPACE-01..04) | Workspace spec test scenarios |
| AC-WS-02 | Themes (app+terminal) import/validate/apply live; no JS/CSS/external fetch; shortcuts configurable with conflict detection (FR-CUSTOM-01..04) | Theme/keybinding validation + UI tests; contrast token tests |

## 7. Synchronization

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-SYNC-01 | Independent offline edits on multiple devices merge; revisions/parents/tombstones/checkpoints follow sync protocol (FR-SYNC-01..03) | Multi-device engine tests with fault provider |
| AC-SYNC-02 | Conflicts (edit/edit, edit/delete, delete/delete) preserve recoverable versions; SSH key/credential and known-host conflicts never auto-resolved (FR-SYNC-04, 05) | Conflict matrix tests + UI resolution tests |
| AC-SYNC-03 | Interrupted upload/download/manifest/head operations, corrupted remote objects, and rate limits leave recoverable state; retries/backoff work (FR-SYNC-06, NFR-REL-03) | Fault-injection matrix at each boundary |
| AC-SYNC-04 | Remote rollback detection works with trusted checkpoint; limitation for newly enrolled devices documented and tested (FR-SYNC-07) | New vs existing device rollback tests |
| AC-SYNC-05 | Provider capabilities respected and honestly reported; no CAS/atomicity claimed where absent (FR-SYNC-08) | Contract tests + capability matrix review |
| AC-SYNC-06 | Remote storage contains only ciphertext/random identifiers; no plaintext hostnames/usernames/keys/passwords/tokens (FR-SYNC-09, NFR-SEC-04) | Remote content/key scan across provider fixtures |
| AC-SYNC-07 | Local Folder and Gist providers work end-to-end; configuration, device enrollment (expiry/single-use), provider migration and verified restore on second device (FR-SYNC-10) | Two/three-device e2e using local folder + mock Gist API |
| AC-SYNC-08 | Google Drive (OAuth PKCE, no client secret) and WebDAV (HTTPS default) pass contract suite; manual live checklist documented (FR-SYNC-10, 11) | Mock OAuth/API/WebDAV contract tests; recorded manual checklist (when run) |
| AC-SYNC-09 | Device removal guidance correctly states copied SSH keys are not revoked and recommends credential rotation (FR-SYNC-12) | Documentation review + UI copy test |

## 8. Productivity, Extensions, nxa

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-SNIP-01 | Snippets support parameters/preview/groups/tags; insert vs execute distinct; destructive/imported snippets require confirmation; never auto-execute (FR-SNIP-01..04) | Snippet tests + terminal fixture |
| AC-EXT-01 | Extension manifests validated; install local package digest-checked/rejected on mismatch; extension inert until enabled with explicit grants (FR-EXT-01, 02) | Installer negative tests; lifecycle tests |
| AC-EXT-02 | Extensions run out-of-process with isolated permissions; cannot read vault/core DB/arbitrary files/env/shell/network (FR-EXT-03, 04) | Default-deny enforcement per method/event; sandbox/secret-access tests |
| AC-EXT-03 | Grants are capability×scope×expiry, revocable immediately; autonomous grants require explicit opt-in; approval UI in trusted shell (FR-EXT-05, 06) | Permissions/revocation/expiry tests; prompt-injection fixtures |
| AC-EXT-04 | Extension protocol isolates malformed/oversized/flooding/crashing/hanging extensions with bounded restarts/timeouts (FR-EXT-06, NFR-SEC-07) | Fuzz/fault tests |
| AC-EXT-05 | Extension UI is declarative whitelist rendered by core; no arbitrary UI/JS; actions scoped (FR-EXT-03) | Protocol validation tests |
| AC-NXA-01 | If nxa interfaces available: adapter enables scoped inspection and approved command execution without exposing raw SSH credentials; otherwise adapter contract + mock tests completed and blocker documented (FR-NXA-01..03) | nxa mock/integration tests; interface inspection record |
| AC-NXA-02 | Remote output/logs/files treated as untrusted prompt-injection content that cannot alter grants/approvals/execute commands (FR-NXA-04) | Injection fixture suite |
| AC-NXA-03 | Sensitive nxa actions audited; cancel/timeout supported; standalone client works with nxa unavailable (FR-NXA-05, 06) | Audit/approval/cancel tests; run with nxa disabled |

## 9. Security, Quality, Packaging, Beta

| ID | Criterion | Verification |
| --- | --- | --- |
| AC-SEC-01 | Local IPC only permits owning OS user and requires per-install token; permissions enforced (NFR-SEC-03) | Peer/permission tests on each OS |
| AC-SEC-02 | Sensitive actions (host-key replacement, dest delete, extension grants, rotation/backup exposure, nxa commands) require explicit confirmation with clear target (NFR-SEC-06) | UI/TUI/CLI confirmation tests |
| AC-SEC-03 | Resource usage bounded for sessions/buffers/transfers/extensions/requests (NFR-SEC-07) | Limit tests + long-running/leak tests |
| AC-A11Y-01 | Keyboard-only operation, screen reader labels/live regions, visible focus, accessible contrast, reduced motion, configurable font sizes up to 200% zoom (NFR-A11Y-01) | axe checks, contrast tests, keyboard Playwright flows, manual screen reader checklist |
| AC-I18N-01 | Graphical UI strings externalized; English initial; reserved locales ready; date/number localized; CJK/IME input works (FR-I18N-01, 02, NFR-A11Y-02) | String lint + CJK input test + locale switch test if translations exist |
| AC-QUAL-01 | CI passes fmt/clippy/typecheck/lint/tests/build/audits on required platforms; no global suppressions; regression test per security/data-loss fix (NFR-MAINT-02, NFR-REL-04) | CI run records; test coverage review |
| AC-QUAL-02 | APIs/formats versioned; migrations/paths documented with ADRs for significant decisions (NFR-MAINT-01) | Spec/ADR review; version fixtures |
| AC-PERF-01 | Startup, connect overhead, input latency, rendering throughput, idle CPU, memory/session, SFTP throughput, vault unlock, sync latency measured before targets and recorded with environment/method (NFR-PERF-01, 03) | Recorded benchmark report; no invented numbers |
| AC-PERF-02 | No blocking operations on async runtime; event-driven instead of polling (NFR-PERF-02) | Code review + runtime monitoring/blocking-detection tests |
| AC-PKG-01 | macOS ARM64, Linux x86_64, Windows x86_64 install/build artifact smoke-tested; platforms claimed only after green CI (FR-PLAT-06, NFR-COMPAT-02) | CI matrix + clean-environment smoke records |
| AC-PKG-02 | Checksums generated; signing/notarization status documented accurately; no secrets in repo | Artifact verification + repository scan |
| AC-DOC-01 | Documentation set complete and consistent; every doc in required structure exists and links resolve | Link check + docs review |
| AC-BETA-01 | Every item in MASTER_PLAN §43 verified by automated test or documented manual checklist | Final acceptance matrix in progress/release notes |

## 10. Requirement Traceability Rule

The feature matrix and requirements must be updated with evidence references (test names, command
outputs, manual checklist IDs) as tasks complete. A requirement is not complete because code
exists; it is complete when its acceptance criterion above is verified and recorded.
