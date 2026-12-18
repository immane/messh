# 0007 — Out-of-Process Default-Deny Extensions and nxa Boundary

- **Status:** Accepted

## Context

Extensions and nxa/AI integration can add value but must never receive unrestricted access to
credentials, the application core, filesystem, shell, or network. Remote output (logs, files,
terminal content) is untrusted and may contain prompt injection. The core must remain fully
functional without extensions or nxa.

## Decision

- Extensions use a versioned declarative manifest with stable IDs and protocol version, local
  package installation with digest validation, and no auto-update. Validated extensions are stored
  inert and run only after explicit enablement.
- Extension runtime is a separate OS process communicating over a validated JSON-RPC/stdio
  protocol (`docs/specifications/extension-api.md`), with restricted environment/filesystem
  permissions and no inherited secrets or vault access. Crash/hang/flood/malformed input is
  contained by timeouts, resource limits, and bounded restarts.
- Permission model is default-deny: capability × scope × expiry, explicit grants/revocation,
  autonomous grants requiring explicit opt-in, approvals rendered by the trusted shell (never by
  extension UI), and audit records for sensitive actions.
- Extension UI is a constrained declarative component protocol validated and rendered by the core
  frontend; no arbitrary HTML/JS/CSS, external fetches, or direct terminal injection.
- Sync/import supports declarative contributions (themes, snippets, workspace/keybinding presets)
  as inert validated data only.
- nxa integration is an adapter over the official extension/tool surface with scoped host/session
  context, read-only inspection within grants, explicit user approval for command execution, exact
  command display, cancellation/timeouts, and audit. Remote content is treated as untrusted input.
  If actual nxa interfaces are unavailable, deliver the adapter contract + mock integration and
  document the blocker; do not grant raw SSH credentials.

## Consequences

- Strong isolation and reviewable permissions reduce risk but add protocol/process/UX complexity
  and may limit extension capabilities compared to in-process plugins.
- Extensions cannot be fully platform-sandboxed identically on every OS in beta; isolation relies
  on process separation, restricted env/cwd/args, protocol validation, default-deny APIs, and OS
  permission practices; platform-specific enhancements remain future work and are documented as
  limitations.
- Prompt-injection tests and protocol fuzzing are mandatory; approvals/grants cannot be altered by
  extension or remote content.
- Alternative considered: in-process WASM plugins (deferred: UI/process integration complexity and
  ecosystem maturity; could be revisited via ADR); unrestricted child processes (rejected:
  violates security requirements).
