# Debugging

## 1. Logging

- Rust uses `tracing` with a redaction layer. Log level controlled by `MESSH_LOG` (for example
  `info`, `messh_core=debug`, `debug`), format by `MESSH_LOG_FORMAT=text|json`.
- Default level `info`. Debug/trace logs must not include passwords, private keys, passphrases,
  tokens, terminal output, or vault plaintext. Secret-bearing request bodies are excluded by
  construction; tests scan logs for fixture secrets.
- Log destination: platform log directory (`messh.log` with size-based rotation). CLI can log to
  stderr when configured; daemon logs to file and stderr when foreground.
- Useful structured fields: `request_id`, `session_id`, `attachment_id`, `host_id` (never host
  credentials), `error_code`, timing/duration, provider kind (not token), extension id.
- Terminal output/input capture is **disabled by default**. An explicit opt-in debug setting may
  capture bounded stream metadata (frame kinds/sizes, not content) or content with a clear warning
  and no sync persistence; never enabled in normal operation.

## 2. Diagnostics: `messh doctor`

`messh doctor [--json]` checks and reports (redacted):

- Effective config path, parse status, unknown/invalid keys.
- Directory locations and permissions; portable/home overrides.
- Vault file presence/format version/lock state; never outputs key material.
- SQLite open/integrity check, schema version, WAL status.
- Daemon socket/pipe presence/permissions, token file presence/permission, daemon version/protocol.
- Web bind/port availability if requested.
- OS keychain availability, SSH agent environment detection.
- Platform/tool versions (app, protocol, OS).
- Never prints secrets or decrypted records; safe to attach to issue reports after user review.

## 3. Daemon Debugging

- Run foreground: `messh daemon start --foreground` (once implemented) to see logs on stderr;
  stop with Ctrl-C gracefully.
- Check status: `messh daemon status`, `GET /api/v1/info`, `GET /api/v1/daemon/status`.
- Socket issues: verify `MESSH_RUNTIME_DIR`, socket permissions 0600/dir 0700, token file readable
  by same user, stale socket cleanup when no lock holder.
- Single-instance conflict: inspect lock file/PID and running process before removing stale files;
  never kill unrelated processes.
- Session issues: list sessions via API/CLI with state/error codes; inspect attachment/input owner
  state; reproduce with fixture SSH server and `MESSH_LOG=debug`.
- Backpressure: look for slow-consumer disconnect events, gap notifications, credit exhaustion
  metrics/logs; verify bounded queue usage not growing in long-running tests.

## 4. SSH Debugging

- Use local fixture `sshd` with debug logging (`sshd -D -d` for verbose server logs, generated
  ephemeral host keys) to reproduce auth/host-key issues without external hosts.
- Enable client debug logging carefully; ensure credentials/passphrases are never logged.
- Distinguish error codes: DNS/network vs timeout vs host-key unknown/mismatch vs auth failure vs
  agent unavailable vs unsupported algorithm.
- Test encrypted keys with wrong/correct passphrase; check agent socket environment for
  GUI-launched daemons.
- For host key mismatch: compare stored/presented SHA-256 fingerprints with server
  `ssh-keygen -lf /etc/ssh/ssh_host_*_key.pub` in the fixture.

## 5. Vault and Encryption Debugging

- Never print/write VMK, KEK, passwords, private keys, or decrypted record payloads to logs or
  debugger output.
- Use test fixtures with low-cost test Argon2id parameters when iterating; default parameters make
  unlock slow by design.
- Error codes distinguish `vault_invalid_password`, `vault_corrupted`, `vault_record_corrupted`,
  `vault_unsupported_version`; inspect envelope JSON structure (no secrets) and DB record metadata
  (id/type/revision/nonce lengths) when diagnosing corruption.
- Rotation journal state is logged with generation/counts only; simulated crash tests exercise
  resume/rollback paths.
- Backup/restore issues: check archive format/KDF parameters and outer decryption; wrong passphrase
  vs tampered file both fail safely.

## 6. Synchronization Debugging

- `messh sync status`, `GET /api/v1/sync/status`, sync events (`sync.*`) show provider id, run id,
  phase, counters, error codes; no object plaintext in logs.
- Use fake/fixture providers for deterministic reproduction (rate limits, partial writes, corrupted
  objects). For local folder provider, inspect remote layout names/ciphertext envelopes (never
  plaintext expected).
- Conflict debugging: compare revisions/parent chains in conflict details; verify both conflict
  copies exist; ensure no automatic resolution occurred for keys/known hosts.
- Rollback errors: inspect local checkpoint per provider/device vs remote head generation/digest;
  only reset checkpoint through explicit audited action when intentional.

## 7. IPC, Web, and Frontend Debugging

- API errors include stable `code` and `request_id`; correlate with daemon logs via `request_id`.
- Local IPC: test with curl/HTTP over Unix socket if available (`curl --unix-socket <path> ...`
  with Authorization header) or a test client; verify 401/403/Origin/Host rules.
- Browser: use devtools network/console; production CSP intentionally blocks eval/inline scripts.
  Development Vite server runs on loopback with its own dev config; never relax production CSP.
- Cookie issues: verify HttpOnly/SameSite/Path/port and that bootstrap token was consumed
  successfully; sessions expire/logout intentionally.
- Tauri devtools for webview during development; release builds disable devtools by default.
- Terminal stream debugging: inspect binary frame kinds/lengths/seq/credit accounting in frontend
  tests or guarded stream inspector; do not log terminal contents by default.

## 8. Database Inspection

- Use `sqlite3 <data>/state.db` read-only for debugging (`-readonly`), or copy DB with WAL files to
  avoid interfering with a running daemon.
- Never paste real vault ciphertext/secrets or personal host lists into issue reports; use synthetic
  fixture data.
- Check `schema_migrations`, table row counts, `deleted_at`/revision fields, `sync_objects.dirty`,
  conflict records. Secret plaintext is not in the DB; only encrypted records exist.

## 9. Common Issues

| Symptom | Likely Cause | Action |
| --- | --- | --- |
| `daemon_unavailable` | Daemon not running/socket mismatch | Start daemon, check `MESSH_RUNTIME_DIR`/socket/token |
| `vault_locked` | Auto-lock/idle timeout/not unlocked | Unlock vault or adjust auto-lock setting |
| `host_key_mismatch` | Server key changed/MITM/test fixture swap | Verify fingerprints out-of-band; replace explicitly only if legitimate |
| `ssh_agent_unavailable` | Agent not running/socket env missing in GUI | Configure agent path/env or use key identity in vault |
| `provider_rate_limited` | Provider limits | Wait for retry-after; reduce sync frequency; check status |
| Sync conflicts keep appearing | Same provider configured with differing vaults/device clocks? | Verify same vault id/device enrollment; inspect conflicts; avoid restoring old backups over new state |
| Frontend can't connect after daemon restart | Old session cookie/token invalid | Reload via `messh web` bootstrap or reconnect client; sessions lost by design |
| Extension failed | Crash/protocol mismatch/hung | Check extension status/error code/logs; disable/update; limits enforced |
| Terminal rendering issues | Emulator/font/CJK settings | Check terminal type, font stack, unicode width; compare xterm.js/TUI versions |

## 10. Issue Reports

Use `messh doctor --json` and redacted logs; include steps to reproduce, versions/commit, OS,
frontend (CLI/TUI/web/desktop), stable error codes, and whether fixture or real host. Never include
passwords, private keys, tokens, vault files, or unredacted terminal content.
