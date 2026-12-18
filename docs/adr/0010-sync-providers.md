# 0010 — Capability-Based Provider API; Local Folder and Gist First

- **Status:** Accepted

## Context

Sync must support user-owned storage providers behind one interface, without the sync engine
depending on any provider, and without assuming capabilities providers lack (CAS, atomic replace,
revision history). Initial providers are Local Folder and GitHub Gist, followed by Google Drive and
WebDAV; more providers are reserved.

## Decision

- Define the versioned async provider interface and registry in
  `docs/specifications/sync-provider-api.md`: info, capabilities, authenticate, health_check,
  list, get, put, delete, get_revision, with optional revision history/batching/locking only where
  genuinely supported. Errors map to stable application codes; operations are cancellable/bounded
  with engine-owned retries/backoff.
- Providers are untrusted byte stores; engine handles all serialization/encryption/merge per ADR
  0006. Provider auth tokens/secrets live in the vault, never in provider logs/config/sync data.
  Remote providers require TLS; OAuth flows use PKCE/state/loopback without embedded client
  secrets; WebDAV requires HTTPS by default.
- Implement Local Folder and GitHub Gist first to validate the engine under weak provider
  semantics, then Google Drive (OAuth PKCE, minimal scope) and WebDAV (capability probe).
  Capability flags must reflect measured behavior; no emulation of unsupported guarantees.
  Provider contract tests with mock servers/fixtures are mandatory for every adapter.
- Multiple providers per vault with independent checkpoints; provider migration = configure target,
  verified push/sync, then retire source. Reserved kinds (S3, Dropbox, OneDrive, Git, self-hosted)
  remain unimplemented until adapter + contract tests + docs exist.

## Consequences

- Sync engine is portable across providers and honest about limitations; Gist-specific and Drive
  API constraints are isolated in adapters and documented in known limitations/provider docs.
- More per-provider testing/verification work (mock servers, OAuth flow tests, manual live
  checklists) and UI for auth/capability/limits.
- OAuth registration/verification/distribution obligations for Drive remain external prerequisites.
- Alternative considered: hardcoding Gist/Drive in engine (rejected: violates separation and
  extensibility); requiring CAS-capable providers only (rejected: excludes Gist/folder); emulating
  CAS via read-modify-write (rejected: unsafe/false guarantees).
