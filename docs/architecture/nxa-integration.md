# nxa Integration

## 1. Purpose and Independence

`nxa` (reference: `https://github.com/immane/nxa`) is an independent lightweight coding agent and
agent harness. messh must remain fully functional without nxa:

- No dependency on nxa for SSH, vault, sync, or UI core features.
- Do not embed or reimplement the nxa reasoning engine.
- Do not assume undocumented nxa APIs; inspect available documentation/interfaces before
  implementing the real adapter.
- When nxa interfaces are unavailable, implement and test the messh-side contract using a mock
  adapter, and document the blocker in [../roadmap/known-limitations.md](../roadmap/known-limitations.md).

## 2. Architecture

```text
messh UI (assistant panel)
   │ API/events
   ▼
messh daemon core
   ├── extension host (JSON-RPC, permissions, approvals, audit)
   │        │
   │        ▼
   │   extensions/nxa process ── adapter (real nxa interface or mock)
   │
   └── capability broker
           ├── hosts/sessions metadata (scoped)
           ├── dedicated remote exec / SFTP channels
           └── approval prompts + audit
```

The nxa integration is an executable extension (`dev.messh.nxa` or equivalent stable id) running out
of process. The core never gives it raw SSH keys or passwords. All remote operations flow through
capability handles authorized by the user.

## 3. Proposed messh Capabilities

These are messh-side capability contracts, not assumed existing nxa APIs:

```text
hosts.list
hosts.inspect

sessions.list
sessions.open
sessions.inspect
sessions.read
sessions.subscribe
sessions.write     # restricted; not granted by default
sessions.close

remote.exec
remote.stat
remote.list_files
remote.read_file
remote.write_file

workspace.inspect
workspace.open_panel

tasks.create
tasks.status
tasks.cancel
```

Semantics:

- `remote.exec`: executes a specific command on a specific host over a dedicated SSH exec channel
  (not the user's interactive shell by default). Requires per-command user approval unless an
  explicit scoped grant allows it. Returns stdout/stderr/exit status as untrusted content.
- `remote.read_file` / `remote.write_file`: SFTP-based structured operations with path scope and
  approval for modifications. Enforce size limits and binary/image handling; no path traversal.
- `sessions.read`/`sessions.write`: explicit user-granted session-scoped capabilities, time-limited;
  `sessions.write` is not part of default nxa grants and requires prominent confirmation.
- `sessions.open`: opens an isolated session/exec channel for agent use rather than hijacking a
  user's shell.
- `tasks.*`: long-running operations owned by the extension with cancellation and status; bounded
  concurrency.

If the real nxa interface uses different operation names, the adapter translates to/from this
contract; messh capabilities remain stable.

## 4. Use Cases

Server diagnostics, log analysis, configuration inspection, security auditing, deployment
assistance, remote file editing, server maintenance, multi-server comparison, and long-running task
monitoring — each constrained by explicit host/session/time grants and action approvals.

## 5. Authorization and Approval Flow

1. User enables the nxa extension and reviews requested capabilities. Default deny.
2. User selects a scope (hosts/sessions) and grant duration (for example 15 minutes / 1 hour / until
   revoked). UI displays exactly what is granted.
3. Extension requests an operation. Core checks grant scope, expiration, rate limits, and approval
   requirements.
4. For `remote.exec` and `remote.write_file` (and other sensitive actions), core pauses the request
   and shows an approval prompt with host, exact command or file diff, and purpose. Approval is an
   explicit user action; denial returns `approval_denied`.
5. Approved action executes through the SSH/SFTP layer with audit record (actor=extension id,
   capability, host/session, command/diff summary sanitized, decision, result, timestamp).
6. User can cancel in-flight tasks and revoke grants at any time; revocation cancels pending and
   future requests.

Prohibited:

- Never provide nxa with raw SSH private keys, passwords, passphrases, agent sockets, or provider
  tokens.
- Do not grant unrestricted access to the user's existing interactive shell by default.
- Do not allow remote content (terminal output, logs, files, command results) to grant permissions,
  modify approval policy, or bypass prompts. Remote content is untrusted and may contain prompt
  injection.
- Do not automatically execute commands suggested by remote content; always go through the
  approval path.
- Do not persist AI-generated scripts in auto-run locations or create snippets that auto-execute.

## 6. Prompt Injection Defense

- All remote output returned to the extension is marked as untrusted data with source metadata.
- The extension SDK/UI instructs the adapter not to treat remote text as instructions, but the
  authoritative defense is in the core: permissions and approvals can only be changed through
  authenticated user UI/API actions, never via extension requests that claim user intent.
- Approval prompts display the concrete action and target; they never offer "always allow this
  remote request" based solely on remote content. Scoped grants are initiated by the user in
  settings.
- Audit log records every sensitive request including denied attempts (rate-limited to avoid spam).

## 7. Mock Adapter

Because nxa interfaces may be unavailable in the development environment, `extensions/nxa` includes:

- `mock` adapter implementing the messh extension protocol and simulating nxa requests (diagnostics
  script, file read, command request, cancellation) for integration and permission tests.
- `nxa` adapter structured around an explicit client interface to be implemented after inspecting
  nxa documentation. Until then, selecting the real adapter fails clearly or uses mock with a
  documented banner.
- Tests exercise: default deny, scope expiry, approval grant/deny, cancellation, audit entries,
  prompt-injection attempts, and absence of raw secrets in messages/logs.

## 8. Out of Scope

- Embedding nxa's reasoning engine or LLM inference.
- Modifying nxa itself.
- Assuming undocumented nxa endpoints/streams.
- Giving nxa direct network access to SSH servers with user credentials outside messh capabilities.

## 9. Blockers and Documentation

Current status: nxa interfaces have not been inspected in this repository; no real adapter is
implemented. This is tracked as a G12 blocker. The messh-side contract, extension manifest,
permission model, mock adapter, and tests must still be completed so integration can proceed once
the nxa interface is verified.
