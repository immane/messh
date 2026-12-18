# Threat Model

## 1. Scope and Method

This threat model covers messh's local application, daemon, frontends (TUI, web, desktop), SSH
engine, vault, synchronization, extensions, and nxa integration. It is reviewed at G0 and at the
end of each security-relevant milestone (G13 final review).

Assets, trust boundaries, and threats are listed with mitigations and residual risks. Threat IDs
(`TH-xx`) are referenced in implementation tasks and tests.

## 2. Assets

1. SSH private keys, passwords, passphrases, and agent identities.
2. Vault Master Key (VMK), master password, recovery key, backup passphrases.
3. Host inventory, connection profiles, known-host trust records, snippets.
4. Terminal input/output and session contents (may contain secrets).
5. Sync provider credentials/OAuth tokens and remote ciphertext.
6. Local database and vault file integrity/availability.
7. Extension permissions, audit records, approval decisions.
8. User's local OS account and local network environment.

## 3. Trust Boundaries and Assumptions

| Boundary | Trusted side | Untrusted side | Notes |
| --- | --- | --- | --- |
| SSH network | Local core | Remote SSH servers | Servers may be malicious and send hostile output |
| Sync storage | Local core | Storage provider | Provider may be compromised, public, or malicious |
| Terminal output | Local terminal emulator/frontend | Remote byte stream | Output is untrusted data |
| Extension boundary | Daemon core/extension host | Extension process | Extension is untrusted code with granted capabilities |
| Remote content vs AI | Core permission enforcement | Remote logs/files/output | Prompt-injection content cannot grant permissions |
| Local IPC | Daemon | Other local processes | Same-user processes are semi-trusted; cross-user processes must be blocked |
| Browser/WebView | Loopback server | Web content/origins | Browser may be compromised or visit hostile pages |
| Local disk | Unlocked process memory | Disk at rest | Disk may be stolen/copied; encryption protects secrets |
| Supply chain | Maintainers/CI | Registries/dependencies/actions | Dependencies may be compromised |

Assumptions:

- The OS account and kernel are not compromised. A compromised OS user account can access process
  memory, the daemon socket token, and local files; this is outside messh's protection boundary.
- Users choose OS-appropriate passwords and protect recovery keys/backups.
- Providers are treated as untrusted even when the user trusts the vendor.
- The system cryptographic primitives/libraries are sound and the RNG is secure.

## 4. Threats and Mitigations

| ID | Threat | Mitigation | Residual risk |
| --- | --- | --- | --- |
| TH-01 | **Malicious SSH server** sends hostile protocol data or terminal escape sequences | Mature `russh` parser, bounded buffers, strict host verification, terminal escape restrictions (OSC 52 off, no local command execution, link scheme allowlist), no auto-responses carrying local sensitive data | Emulator/library 0-days; obscure sequences ignored safely; user-visible content spoofing remains possible |
| TH-02 | **Compromised storage provider** reads or modifies sync data | Client-side encryption before upload; AEAD with AAD binding ids/revisions; integrity hashes; rollback detection with trusted checkpoints; per-device heads | Metadata leakage: vault id, device ids, opaque UUID-based object keys, sizes/timing; rollback on newly enrolled device undetectable |
| TH-03 | **Stolen device** exposes credentials | Vault encrypted at rest with Argon2id + XChaCha20-Poly1305; auto-lock; keys only in unlocked process memory; OS keychain opt-in is a user choice with documented weaker boundary; 0600 permissions | Weak master password can be brute-forced offline; unlocked running session can be accessed by OS-level attacker; best-effort memory zeroization |
| TH-04 | **Malicious extension** steals secrets or executes commands | Out-of-process, default-deny capabilities enforced by core, no raw secrets, scoped/time-limited grants, per-action approvals for exec/write, revocation, audit, message/size limits | Same-OS-user process can read user files/network unless OS sandboxing is later added; user may grant broad permissions; malicious extension UI could trick user (mitigated by clear prompts, limited UI privileges) |
| TH-05 | **Malicious terminal escape sequences** (clipboard writes, window manipulation, hyperlinks, local command injection) | Terminal emulator configured with restricted handlers; OSC 52 disabled by default; link allowlist + explicit open; no local command execution from terminal; CSP; TUI emulator restrictions | Emulator implementation bugs; user-enabled OSC 52 could allow clipboard overwrite (documented) |
| TH-06 | **Compromised browser session** accesses terminal data/operations | Loopback-only by default, bootstrap token single-use + short TTL, HttpOnly SameSite=Strict cookie, Origin/Host validation, CSP, logout, short session expiry, no remote bind | Any script running in the authorized page origin or a compromised WebView can perform permitted operations; browser extensions/malware on the device are outside the boundary |
| TH-07 | **Cross-site WebSocket hijacking** attaches to session stream/events | Authenticate WS with session cookie or bearer; validate Origin against loopback origin; reject cross-origin upgrades; per-connection authorization and attachment tokens | Browser origin parsing bugs; compromise of the frontend origin itself |
| TH-08 | **CSRF** sends state-changing requests | SameSite=Strict cookie, required custom header `X-Messh-Requested-With` forcing preflight, Origin/Referer validation, no permissive CORS, destructive operations require explicit confirmation in body/UI flow | Misconfigured reverse proxy for remote access (documented requirement to preserve headers/auth) |
| TH-09 | **XSS** in the frontend leads to API/terminal access | React escaping, no `dangerouslySetInnerHTML` for untrusted content, strict CSP without unsafe-inline/eval, sanitize terminal titles, no arbitrary theme JS, validated workspace/theme JSON, dependency audits | A frontend dependency vulnerability could enable XSS; CSP reduces impact; terminal output rendered by xterm.js outside HTML interpretation |
| TH-10 | **DNS rebinding** makes a malicious site reach the loopback server | Host header allowlist of loopback names/configured host; Origin validation; custom header/CSRF; bootstrap token required; browser DNS rebinding cannot read responses without passing Host/Origin checks | Local proxies that rewrite Host headers; documented reverse-proxy config |
| TH-11 | **Local unauthorized process** (different user or sandboxed app) connects to daemon | UDS dir 0700/socket 0600 + peer UID check; Windows named-pipe user-only SD; bearer token file 0600; loopback server requires bootstrap/session | Same-user malicious process is trusted (can read token file); local malware is outside boundary |
| TH-12 | **Credential theft** via logs, errors, APIs, frontends, sync, extensions | No plaintext secrets in config/DB/logs; redaction layer; typed secret handles; API metadata-only responses; raw keys never returned to frontends/extensions; encryption before sync; audit without secrets; tests grep logs/DB | Memory inspection by same-user/OS-level attacker; accidental user export with confirmation |
| TH-13 | **Remote prompt injection** manipulates AI extension to execute harmful actions or grant permissions | Core-only permission enforcement; content cannot change grants; explicit approval prompts showing exact action/target; dedicated exec channels; defaults deny; untrusted content labeling; no auto-execution of suggested commands | User may approve a harmful command after misleading text; mitigated by clear target/diff display and warnings |
| TH-14 | **Supply-chain attack** via compromised crate/npm package/GitHub Action | Lockfiles, `cargo audit`/`cargo deny`, pnpm audit, pinned actions by SHA, Dependabot, least-privilege CI tokens, reviewed dependency additions, license policy, signed release artifacts, SBOM | Maintainer account compromise upstream before advisory; relying on registry integrity; mitigation includes review thresholds and reproducible lockfiles |
| TH-15 | **Synchronization rollback** replaces remote data with older valid ciphertext | Trusted local checkpoints per device/head; regression triggers `sync_rollback_detected` and requires explicit user re-trust; providers with revision history use advisory checks | Newly enrolled devices lack checkpoints; provider can hide newer objects from a device with stale checkpoint if it never saw them (documented) |
| TH-16 | **Synchronization corruption** causes data loss or crashes | AEAD + hash verification, schema validation, immutable objects, conflicts never auto-discarded, transactional local apply, corrupted remote objects skipped/reported, backups | Provider deletes all remote objects and local device lost simultaneously (needs backup); bug in merge logic (tested/property-tested) |
| TH-17 | **Malicious configuration/theme/workspace import** injects code or unsafe settings | JSON/TOML schema validation, no JS in themes/workspaces, path traversal rejection, size limits, snippet import never auto-executes, imported workspace missing panel handling, credentials excluded from non-sensitive export | User manually trusts malformed data that passes schema; future feature creep adding executable fields must be reviewed |
| TH-18 | **Accidental destructive operations** (delete host/key, overwrite remote file, terminate sessions) | Explicit confirmation for destructive actions, conflict detection, safe temp+replace for remote edits, soft delete + tombstone retention, backup before key rotation/restore, audit log | User confirms mistakenly; UI must clearly identify target and consequences |
| TH-19 | **Remote server disconnects/network failure** causes lost input/session confusion | Session state machine, no input replay, clear states/errors, bounded buffers, detached sessions, explicit reconnect semantics | Remote shell state lost on disconnect (SSH limitation) |
| TH-20 | **Denial of service / resource exhaustion** (large output, many sessions, extension flood, huge files, rapid requests) | Bounded ring buffers, credit flow control, connection/request/session/transfer limits, message size limits, rate limits, streaming file I/O, timeouts | Misbehaving remote server can still consume bandwidth/CPU up to configured limits; quotas documented |
| TH-21 | **Keychain compromise/abuse** | Opt-in keychain unlock, documented weaker boundary, password fallback, no deletion on failures | Anyone with unlocked OS session may access keychain item |
| TH-22 | **Audit/log tampering** by local process or extension | Append-only audit table written by core; extensions cannot write audit entries; logs 0600; bounded retention; no secrets | Same-user attacker can modify local DB; audit is for accountability/visibility, not tamper-proof remote attestation |
| TH-23 | **Host key MITM / changed server key** | Always verify; mismatch fails closed before auth; explicit override with confirmation + audit; known-host sync conflicts never auto-accepted | User may manually override incorrectly; TOFU first connection can be MITM'd if user accepts wrong fingerprint (mitigated by displaying fingerprint for out-of-band verification) |

## 5. Security Defaults Checklist

- Web server loopback-only; remote access disabled by default and requires TLS + app auth.
- Host key verification always enabled; no "off" mode.
- SSH agent forwarding disabled by default.
- Credential logging disabled; redaction always on.
- Terminal recording disabled by default.
- Extensions denied permissions by default; executable extensions inactive until enabled.
- Sensitive sync data encrypted; provider sees ciphertext only.
- Tauri capabilities minimized (no shell/fs plugins).
- CSP strict; authenticated WebSocket; Origin/Host validation; session authorization; size/rate
  limits.
- Local IPC permissions 0700/0600 and token auth.
- Explicit confirmation for sensitive actions.
- Bounded resources for sessions, buffers, transfers, extensions, requests.

## 6. Out-of-Scope Threats

- Compromised OS, kernel, firmware, or hypervisor.
- Physical attacks on an unlocked device or hardware key extraction.
- Malicious modifications to the user's own build from source.
- Coercion ("rubber-hose") of the user.
- Side-channel attacks on cryptographic libraries (beyond using mature libraries).
- Attacks requiring code execution as the same OS user outside isolated extension boundaries (the
  extension permission model limits API access, not OS access).

## 7. Review Triggers

Update this document and add tests when:

- Adding a network listener, provider, or remote access feature.
- Adding a capability or changing extension permission rules.
- Changing vault cryptography, envelope format, or key hierarchy.
- Adding a terminal escape handler, clipboard behavior, or hyperlink opening.
- Changing sync protocol/checkpoint/GC behavior.
- Adding a dependency that crosses a trust boundary (network, parsing, crypto, WebView).
