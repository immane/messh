# 0004 — russh Native SSH Backend Behind Transport Abstraction

- **Status:** Accepted

## Context

SSH is the core capability and must support interactive shells, PTY, exec, SFTP, forwarding,
authentication methods, host verification, and advanced SSH workflows across macOS, Linux, and
Windows. OpenSSH is ubiquitous but external; relying on a system binary complicates portability,
testing, and ownership of host-key verification. Requirements demand a transport abstraction with
a native backend and a reserved OpenSSH backend interface.

## Decision

- Define an SSH transport abstraction in core that exposes connections, authentication, sessions/
  channels, PTY, exec, SFTP, forwarding, and typed errors without leaking backend-specific types.
- Implement the native backend using `russh` (and `russh-sftp` for SFTP) with `ssh-key` for key
  parsing/encoding. Verify algorithm support and security response process during G1; record the
  pinned versions in Cargo manifests.
- Host-key verification is enforced **in messh's core before authentication**: unknown/mismatch
  decisions follow `docs/security/host-verification.md`; changed keys fail before any auth attempt
  and require explicit audited replacement. Backend defaults that auto-accept keys must never be
  used.
- Cancellation, timeouts, keepalive, bounded buffers, and cleanup are owned by the core session/
  daemon layers around the backend.
- Keep the OpenSSH backend interface reserved for future use (for example if specific algorithm or
  certificate requirements cannot be met); do not invoke an external `ssh` binary for core flows.

## Consequences

- Core can enforce consistent host verification, auth method ordering, error taxonomy, and
  streaming across all frontends.
- russh feature coverage/algorithm differences must be tested against fixture servers; gaps are
  documented/configured rather than assumed. If russh lacks a required capability, an ADR and
  OpenSSH backend or alternative native implementation may be required after evaluation.
- Rust SSH stack and key-parsing crates become security-critical dependencies under audit/supply-
  chain policy.
- Alternative considered: shelling out to OpenSSH (rejected: host-key/auth UX and verification
  ownership, portability, PTY/stream control, and consistency across embedded/daemon modes are
  harder to guarantee); libssh2 bindings (rejected: C dependency/portability and maintenance
  considerations).
