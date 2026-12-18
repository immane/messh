# Testing Strategy

## 1. Principles

- Testing is mandatory and part of every task's acceptance; no placeholder tests to satisfy counts.
- Never use real user credentials, real private keys, or public SSH servers in tests. Generate
  throwaway fixtures.
- Tests are deterministic and hermetic: temporary directories, injected clocks/IDs, ephemeral
  loopback ports, no external network dependency in normal CI.
- Security-sensitive paths require negative/adversarial tests, not only happy paths.
- Fixing a bug or vulnerability adds a regression test.
- Do not claim test results without running the commands and recording output.

## 2. Test Levels

| Level | Scope | Tools | Location |
| --- | --- | --- | --- |
| Rust unit tests | Domain logic, crypto, parsers, state machines | `cargo test` / `cargo nextest` | Inline `#[cfg(test)]` |
| Rust integration tests | Store migrations, vault flows, sync multi-device, API handlers | cargo tests + temp dirs/fake providers | Crate/workspace `tests/` |
| SSH/SFTP integration | Real protocol against local OpenSSH fixture | russh + fixture sshd | `tests/ssh/` or crate tests |
| Provider contract tests | Each storage provider adapter against fixtures/mocks | Test server/temp folder | `crates/sync` tests |
| Frontend unit/component | Components, hooks, API client, validators | Vitest + Testing Library | `apps/web`, `packages/*` |
| Frontend e2e | Browser flows against test daemon | Playwright | `apps/web/e2e` or `tests/e2e` |
| Desktop smoke/manual | Tauri shell, native dialogs, file drop, packaging | Tauri tests/manual checklist | Documented in release/testing docs |
| Cross-platform CI | Build/test matrix | GitHub Actions | `.github/workflows` |

## 3. Required Test Coverage by Area

### Core/Storage

- Migrations from every released schema fixture; rollback on failure; newer schema refusal.
- Repository CRUD, revisions, tombstones, foreign key behavior, transaction atomicity.
- Corruption handling and backup/restore helpers.

### Vault (see [../security/encryption.md](../security/encryption.md))

- Create/unlock/lock; wrong password/recovery key; KDF parameter bounds; KDF upgrade.
- AEAD tamper tests on nonce/ciphertext/AAD fields/header/generation.
- Password change rewrap preserves records; key rotation re-encrypts all records and crash
  resume/rollback at batch boundaries; recovery key invalidation after regeneration.
- Backup/restore round-trip, wrong passphrase, truncated/tampered archive.
- No plaintext secrets in DB/logs/API (fixture scan).

### Host Verification and SSH (see [../security/host-verification.md](../security/host-verification.md))

- Success/failed auth for password, key, encrypted key, agent, keyboard-interactive.
- Unknown host ask accept/reject/cancel; strict; accept-new; changed key fails before auth
  (assert server receives no auth attempt); explicit replacement + audit.
- Non-default ports, multiple host key algorithms, OpenSSH known_hosts import (plain/hashed).
- Cancellation during connect/auth; timeouts; keepalive failure; network interruption.
- Concurrent sessions; large output; slow consumer; graceful shutdown/cleanup.
- Non-interactive exec stdout/stderr/exit status/cancel.
- SFTP list/stat/mkdir/rename/delete/chmod/upload/download/symlink safety/path traversal/
  interrupted transfers/atomic replace/precondition conflict.
- Advanced G7 tests when implemented: jump hosts, forwarding bind restrictions, certificates.

### Sessions and Terminal Stream (see [../specifications/terminal-stream.md](../specifications/terminal-stream.md))

- State machine transitions and invalid transition rejection.
- Attach/detach, multiple attachments, independent cursors, buffer retention/gap, ownership
  claim/release/takeover, non-owner input/resize rejection, resize bounds.
- Credit flow control stop/resume, over-ack clamp, slow consumer disconnect, bounded memory under
  large output.
- Daemon shutdown/frontend crash isolation; sessions survive frontend close; no input replay.
- Malformed frames, oversized input, protocol close codes.

### Synchronization (see [../specifications/sync-protocol.md](../specifications/sync-protocol.md))

- Fake in-memory provider with fault injection (no-CAS, partial writes, size limits, rate limits,
  corruption, missing objects, revision history).
- Multi-device scenarios: offline concurrent edits, edit/delete/delete-delete conflicts, credential
  and known-host conflicts preserved, conflict resolution, interruption at each upload/head/apply
  boundary, corrupted remote object, rollback detection existing vs new device, GC retention,
  provider migration, device enrollment package expiry/reuse.
- Remote content scan: no plaintext hostnames/usernames/keys/passwords in provider bytes/keys.
- Provider contract tests for local folder, Gist (mock HTTP), Drive (mock OAuth/API), WebDAV
  (mock server), including auth failure/refresh/token non-leakage.

### IPC/API/Web Security

- UDS/named-pipe permissions and token auth; peer UID checks where available.
- Loopback bootstrap single use/expiry; cookie flags; logout.
- Origin/Host validation incl. DNS rebinding Host header; CSRF header requirement; preflight
  restrictions; CSP headers; static path traversal rejection.
- WebSocket auth/origin/size/malformed frames; slow consumers; event replay/resync.
- Request size/rate limits; unsupported API version; error envelope/code stability.
- Extension API: see below.

### Extensions and nxa (see [../security/extension-security.md](../security/extension-security.md))

- Default deny for all capabilities; scope/expiry/revocation; approval approve/deny/expiry;
  autonomous grants explicit.
- Protocol robustness (malformed JSON, oversized, unknown methods, crash/hang/flood, duplicate
  IDs, invalid params).
- Secret non-exposure across all methods/errors/events.
- Prompt injection fixtures: remote content cannot alter grants/approvals.
- UI component whitelist validation and action scoping.
- nxa mock adapter end-to-end: scoped inspection, command approval, audit, cancellation, no raw
  credentials.

### Frontend

- Component tests: dialogs (focus trap, defaults), host editor validation, command palette, host
  key prompt, approvals, conflicts, theme switch, workspace panels.
- API client: error mapping, reconnect/resubscribe, bootstrap flow, binary terminal frames, credit
  accounting, gap display.
- Accessibility: axe checks, keyboard-only flows, contrast token tests, responsive viewport tests.
- E2E (Playwright) with test daemon + fixture SSH: onboarding/vault, add host/connect terminal,
  workspace save/restore, SFTP transfer, sync conflict resolution, extension approval, vault
  recovery flows where feasible.

## 4. Security and Fuzz Testing

- Property-based tests/fuzzing for:
  - Vault envelope/envelope parser and record ciphertext bounds.
  - Sync object/manifest envelope parser, base64 decoding, chunk reassembly, merge idempotence/no
    loss invariants.
  - Terminal frame parser and escape-sequence fixtures.
  - OpenSSH config/known_hosts import parsing.
  - Workspace/theme JSON validation.
  - Extension JSON-RPC framing/validation.
- Malicious terminal output fixtures: OSC 52 clipboard, OSC 8 hyperlinks (allowed/rejected
  schemes), window manipulation, oversized titles, DCS/APC sequences; verify restrictions.
- Tests assert bounded memory/time on malicious inputs (no unbounded allocation/panic).

## 5. Performance Testing

- Establish baselines before optimization targets (see NFR-PERF): startup time, connect overhead,
  input latency, terminal throughput, memory per session, idle CPU, large output behavior, SFTP
  throughput, vault unlock latency, sync latency.
- Record environment, methodology, commit, and results in progress/benchmark docs; never invent
  numbers.
- Long-running tests: idle sessions CPU/memory stability, repeated connect/terminate cycles,
  leak checks (fd/handle counts, RSS plateau), slow consumer/backpressure behavior.

## 6. Test Infrastructure

- SSH fixtures: containerized OpenSSH pinned by digest or local temporary sshd; helper scripts
  generate keys/configs and allocate ports; wait-for-readiness with timeout; clean teardown.
- Fake providers/OAuth servers run in-process on loopback; no live GitHub/Google calls.
- Test daemon harness uses temp `MESSH_HOME`, random/ephemeral socket paths, ephemeral ports;
  ensures child processes terminated.
- Test-only Argon2id parameters (low cost) clearly marked non-production in test helpers; at least
  one default-parameter vector test (can be slow-marked) to validate bounds.
- Deterministic IDs/clock injection for snapshot/merge tests.

## 7. Commands (Target)

```bash
cargo test --workspace                  # or cargo nextest run
cargo test --workspace --features ssh-fixtures   # if feature-gated fixtures
pnpm -C apps/web test
pnpm -C apps/web test:e2e               # Playwright
pnpm -C packages/api-client test
cargo audit && cargo deny check
pnpm audit
```

Exact scripts/features are defined in G0 and documented in root `README.md`/CI workflows.

## 8. CI and Quality Gates

- Every task: relevant tests pass, formatting/clippy/typecheck pass, docs updated, commit created.
- PR CI: Rust fmt/clippy/unit+integration tests, frontend lint/typecheck/tests/build, dependency
  audits.
- Platform matrix: macOS ARM64, Linux x86_64, Windows x86_64 builds/tests; extra targets
  best-effort. Integration tests requiring sshd run where supported or in Linux containers.
- Do not disable/skip failing tests to pass CI; quarantine requires documented issue and plan. No
  global warning suppression.
- Coverage metrics, if added, are informational and must not replace behavioral/security tests.
