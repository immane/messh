# Extension Security

## 1. Security Model Summary

- Extensions are untrusted by default.
- Executable extensions run out of process and communicate via JSON-RPC over stdio.
- Capabilities are granular, default-deny, scoped (host/session/path/time), and enforced by the core
  on every request.
- Sensitive actions require per-action user approval unless an explicit scoped autonomous grant was
  created by the user.
- Extensions never receive raw SSH keys, passwords, passphrases, vault master keys, or provider
  tokens.
- Remote content cannot grant permissions or bypass approvals.
- Permissions are device-local and never synchronized automatically.

## 2. Enforcement Points

| Control | Where enforced | Notes |
| --- | --- | --- |
| Capability grant check | Core extension host before dispatch | Scope, expiration, revocation checked per request |
| Sensitive action approval | Core approval broker + UI | Approval bound to exact action/target/purpose; expires |
| Secret isolation | Vault/core typed APIs | No API returns raw secret material to extension |
| Resource limits | Extension host | Message size, in-flight count, timeouts, rate limits, process kill |
| Protocol validation | Extension host | Schema/version/JSON-RPC validation; unknown methods rejected |
| Event/audit integrity | Core | Extensions cannot emit core events or write audit entries directly |
| UI confinement | Frontend panel sandbox / constrained protocol | Extension UI cannot call arbitrary daemon APIs |
| Process lifecycle | Daemon | Spawn without shell, kill on disable/revoke/crash |

Frontend restrictions alone are never considered sufficient; all authorization is enforced in the
core.

## 3. Capability Grants

- Installation records requested capabilities; none are granted automatically.
- Grant UI shows extension identity, capability, scope, reason, and risk. Sensitive capabilities
  (`sessions.write`, `remote.exec`, `remote.write_file`, `sessions.close`) require explicit
  confirmation and display of scope.
- Grants have:
  - extension id;
  - capability string;
  - optional host/session/path scope;
  - expiration (optional for non-sensitive; required for autonomous/sensitive grants);
  - created_at, created_by (local user), revoked_at;
  - autonomous flag (L4) only for explicitly scoped grants with clear warning.
- Grant changes take effect immediately; active in-flight requests recheck authorization before
  performing side effects.
- Grants are not synchronized. If a user launches a second device with synced extension settings,
  permissions remain denied until granted locally.

## 4. Approval Flow

1. Extension calls a capability method (for example `remote.exec`).
2. Host verifies grant and scope; if the operation requires approval (default for exec/write/close
   unless covered by an explicit autonomous grant), creates an approval request with:
   - extension id and name;
   - capability and target (host name/id, exact command text or file path + diff summary);
   - purpose/reason from extension (untrusted text, clearly labeled);
   - expiration time.
3. UI shows the approval prompt to the user. Origin/source is clearly the extension, never the
   remote host.
4. User approves or denies. Core records audit entry (approved/denied) with redacted details.
5. On approval, the core itself performs the operation through SSH/SFTP/session services; the
   extension receives only results (untrusted content), not secret handles.
6. Denied/expired approvals return `approval_denied`/`approval_expired`.

Approval decisions cannot be influenced by extension-supplied UI inside the approval prompt; the
prompt is rendered by the trusted frontend shell. Extension text is displayed as quoted data with
length/control-character limits.

## 5. Remote Content and Prompt Injection

- Remote terminal output, files, logs, and command results are marked untrusted.
- The core never derives permission decisions from content or from extension messages claiming user
  consent.
- Approval prompts always show exact target/command/diff, never "run whatever the remote server
  requested".
- Extension requests to modify permissions, settings, or approval policy are not part of the
  capability API; any such operation requires the user to act in settings UI directly.
- Audit records include denied attempts (rate-limited) to surface suspicious behavior.

## 6. Isolation Limits and Roadmap

Initial isolation:

- Separate process (crash/resource isolation, killable).
- No access to daemon memory/keys/sockets/tokens.
- Same OS user filesystem/network access is **not** blocked initially. A malicious extension can read
  files the user can read or make direct network connections, bypassing messh capability APIs.
- Therefore executable extensions are untrusted software: users must install only trusted
  extensions; installation/enabling shows a clear warning.

Future platform sandboxing (post-beta, documented as not present until implemented):

- macOS: App Sandbox/seatbelt profiles, sandbox-exec restrictions.
- Windows: AppContainer/low-integrity token.
- Linux: bubblewrap/namespaces/seccomp where available.
- These require packaging/runtime support and must not be claimed before tests demonstrate them.

Process isolation does not protect against kernel/OS vulnerabilities or extensions that exploit the
user's ambient authority. This limitation is documented in user-facing extension installation text.

## 7. Extension Packaging and Provenance

- Extension manifests are validated strictly (schema version, IDs, entrypoint paths without
  traversal, no shell metacharacters, declared capabilities subset of known capabilities).
- Installing executable extensions from synced metadata is forbidden. Only declarative presets may
  sync when explicitly enabled and validated.
- Optional package signatures/checksums provide provenance; unsigned local development extensions
  are allowed only with explicit developer mode or clear warning and remain inactive until enabled.
- Extension updates re-check manifest/capabilities. New capabilities require new user grants; a
  previously granted sensitive capability is not silently expanded by scope changes.
- Uninstall removes the extension, its settings, and grants after confirmation; extension data
  directory is deleted safely within the extension data path.

## 8. Storage Provider Extensions (Reserved)

If extensions later implement sync providers:

- Interface runs out of process; core sends plaintext? No — final design must keep encryption keys
  inside the core and pass only ciphertext operations to provider extensions. Provider extensions
  must not receive VMK or plaintext records.
- Provider extension gets only OAuth/provider credentials through a scoped broker if allowed, or
  performs OAuth via core-mediated flows.
- Contract tests enforce ciphertext-only behavior.

## 9. Limits and Failure Handling

Defaults (bounded/configurable):

- Max message size 1 MiB; max line length enforced before JSON parse.
- Max in-flight requests 32; request timeout 30 s default (long tasks use `tasks.*` with explicit
  cancellation/status).
- Max extensions 16 active; max log retention bounded; max UI updates rate-limited.
- Crash isolation: host reaps process, fails pending requests with `extension_crashed`, emits
  notification. No automatic infinite restart loop.
- Hung extension: shutdown request then kill after timeout (default 5 s).
- Output floods: stderr/stdout limits enforced; extension terminated if exceeding limits.

## 10. Audit

Audit records include:

- Install/enable/disable/uninstall, manifest version.
- Permission grants/revocations (capability/scope/expiry).
- Sensitive operation requests and decisions (approved/denied/expired), target host/session,
  command/path summary (secrets redacted), result status.
- Protocol/limit violations and forced terminations.

Audit is local, append-only from the core's perspective, bounded retention, and not modifiable by
extensions.

## 11. Security Test Requirements

1. Default deny: every capability call without grant → `permission_denied`.
2. Scope enforcement: host A grant cannot access host B/session B/path outside scope.
3. Expiry and revocation cancel/deny in-flight and subsequent requests.
4. Approval required for exec/write; denial/expiry paths; approval cannot be self-granted by
   extension messages or remote content.
5. Secret non-exposure: exhaustive API surface checks that no raw keys/passwords/tokens are returned
   in any response, error, or event.
6. Protocol robustness: malformed JSON, unknown methods, invalid params, oversized frames, deep
   nesting, killed process mid-request, slow reader/writer.
7. Crash/flood isolation: daemon remains healthy; limits enforced.
8. Prompt injection fixtures: remote output containing instructions/permission requests has no
   effect on grants/approvals.
9. Tauri/web frontend extension panel cannot escape capability checks.
10. Audit entries created for grants, approvals, denials, revocations, violations.
