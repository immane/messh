# Synchronization Provider API Specification (v1)

## 1. Purpose and Boundaries

This document defines the versioned asynchronous storage-provider abstraction used by the
synchronization engine. Providers are **untrusted byte stores** addressed by opaque string keys.
The engine (not providers) handles serialization, encryption, manifests, revisions, merge,
conflicts, and checkpoints as defined in [sync-protocol.md](sync-protocol.md).

- The synchronization core depends only on this interface, never on GitHub Gist, Google Drive, etc.
- Providers receive only ciphertext and random identifiers; no hostnames, usernames, keys,
  passwords, or human-readable object names.
- Provider implementations own authentication mechanics and HTTP/filesystem transport but hand
  credentials to the vault/storage layer; they never persist tokens themselves.
- Capabilities are declared honestly; the engine adapts to them and never claims unsupported
  guarantees (e.g., compare-and-swap) exist.

## 2. Interface Versioning

- Interface version: `1`. Breaking changes require a new interface version constant and ADR; the
  engine negotiates/validates the provider's implemented version at registry load.
- Provider kind identifiers are stable strings: `local-folder`, `github-gist`, `google-drive`,
  `webdav`, with reserved future kinds `s3`, `dropbox`, `onedrive`, `git`, `webdav-remote`,
  `messh-server`, and custom out-of-tree adapters behind feature flags.
- Provider configuration is split: non-secret settings live in config records; secrets/OAuth
  tokens live in the encrypted vault or OS keychain (never in provider logs, sync payloads, or
  plain config files). Exact config keys are in [configuration.md](configuration.md).

## 3. Core Types

Illustrative Rust shape (implementation may use async traits/boxed futures; names/fields are
normative in spirit):

```rust
pub struct ProviderInfo {
    pub kind: String,
    pub display_name: String,
    pub account_label: Option<String>, // e.g., masked login or folder path, non-secret
}

pub struct ProviderCapabilities {
    pub conditional_write: bool,   // put-if-unchanged/precondition support
    pub atomic_replace: bool,      // whole-object replace is atomic (temp+rename or server semantics)
    pub revision_history: bool,    // server keeps previous versions accessible
    pub immutable_objects: bool,   // objects can be created and never overwritten
    pub batch_operations: bool,
    pub remote_locking: bool,
    pub max_object_bytes: u64,     // per stored file/object limit (chunking threshold)
    pub max_manifest_bytes: u64,
    pub supports_listing_prefix: bool,
    pub rate_limit_hint: Option<RateLimitHint>,
}

pub struct ObjectMeta {
    pub key: String,
    pub size: u64,
    pub revision: Option<String>,  // provider revision/etag/version if available
    pub modified_at: Option<String>, // RFC3339, informational
}

pub struct PutOptions {
    pub content_type: Option<&'static str>, // application/octet-stream only; providers must not mime-sniff
    pub precondition: Option<Precondition>, // e.g., If-Match revision or If-None-Match: *
}

pub enum Precondition { IfAbsent, IfRevision(String) }

pub enum ProviderError {
    AuthRequired, AuthFailed, Forbidden,
    NotFound, PreconditionFailed,
    RateLimited { retry_after_secs: Option<u64> },
    TooLarge { limit: u64 },
    Unsupported { capability: &'static str },
    Network { retryable: bool, message: String },
    ProviderCorrupt { message: String },
    Cancelled,
    Other { code: String, message: String },
}
```

Errors map to stable application error codes (`sync_provider_auth_required`,
`sync_provider_auth_failed`, `sync_provider_forbidden`, `sync_provider_rate_limited`,
`sync_provider_too_large`, `sync_provider_unsupported`, `sync_provider_network`,
`sync_provider_corrupt`, `sync_cancelled`) and never include token/credential values.

## 4. Required Operations

All operations are async, cancellation-safe, bounded, and take a logical prefix/key in the
namespace `messh/v1/<vault_id>/...`:

| Operation | Semantics |
| --- | --- |
| `info() -> ProviderInfo` | Static/provider identity; may perform no network I/O. |
| `capabilities() -> ProviderCapabilities` | Local declaration of supported guarantees/limits; must match actual behavior (verified by contract tests). |
| `authenticate(flow) -> AuthOutcome` | Interactive/refresh auth orchestration; opens browser/device flow via injected UI hooks, returns tokens to vault caller for storage; never writes tokens to disk itself or logs them. |
| `health_check() -> HealthStatus` | Lightweight authenticated check (list root/create capability probe where safe); no mutation of object data. Reports auth/rate-limit/connectivity state. |
| `list(prefix) -> Vec<ObjectMeta>` | List objects under prefix; pagination handled internally; may return only key/size/revision. Missing prefix returns empty. |
| `get(key) -> Option<Vec<u8>>` | Fetch raw bytes with bounded size (caller-specified max expected); `None` on NotFound. Verifies length/hash at engine level. |
| `put(key, bytes, options) -> PutResult` | Create or replace raw bytes; honors preconditions when `conditional_write` is true, otherwise behaves as last-writer-wins and must report actual capability. Returns provider revision when available. |
| `delete(key) -> ()` | Delete object; idempotent (missing is success). |
| `get_revision(key) -> Option<String>` | Current provider revision/etag for concurrency checks; `None` if unsupported or object missing. |

Optional operations declared by capabilities:

- `revision_history(key)` / `get_at_revision(key, rev)`: enumerate/fetch historical versions when
  provider supports it (used as rollback evidence/diagnostics, never assumed).
- `batch_get` / `batch_put` / `batch_delete`: batching only when the provider guarantees bounded
  request size/semantics; engine falls back to single operations.
- `lock`/`unlock`: only for providers with real remote locking; engine's protocol does not require
  it.
- `get_quota()`: optional informational quota/usage for UI.

## 5. Authentication and Secret Handling

- **Local Folder:** no network auth; validates folder existence, read/write permissions, and
  capability to create temp files/rename. Path is non-secret config.
- **GitHub Gist:** OAuth device flow (preferred) or masked PAT input; minimal scope (Gist). Tokens
  stored in vault (service account/token record), never in config. Refresh/re-auth on 401/403.
  Token never sent to any host except GitHub API over TLS.
- **Google Drive:** OAuth 2.0 authorization code + PKCE, loopback redirect; no embedded client
  secret assumed (public native client with PKCE); minimal scope for app data folder or
  `drive.file` (chosen scope documented during implementation); consent/verification and
  distribution requirements documented in user/provider docs. Refresh token stored in vault.
- **WebDAV:** username/password or bearer token stored in vault; HTTPS required by default with
  explicit localhost exception; rejects unencrypted remote credentials unless user explicitly
  opts in with warning.
- OAuth callback servers bind loopback ephemeral port only, validate `state`, time out, and close
  after one code; auth UI hooks (open browser, show code) come from the frontend/CLI layer.
- Tokens are never logged, never included in sync object/config/sync payloads, and are zeroized on
  drop; provider instances receive short-lived auth handles from the core callback, not the vault.
- Auth errors distinguish missing credentials, expired/revoked grants, insufficient permission,
  and provider-side rate limiting; UI prompts re-auth without deleting data.

## 6. Provider Capabilities Matrix (Initial Providers)

| Capability | local-folder | github-gist | google-drive | webdav |
| --- | --- | --- | --- | --- |
| conditional_write | yes (create-new; rename-based replace) | pending verification in G9; must not be assumed (engine design does not require cross-device CAS) | yes where Drive If-Match/revision preconditions are supported (verified in G9) | partial (If-Match/ETag if server supports; probe) |
| atomic_replace | yes (temp file + rename) | no (file-level update; head writes validated by AEAD; interrupted updates tolerated) | partial (single-file update may not be atomic; head validated) | server-dependent; probe |
| revision_history | optional (implementation may retire versions; not relied on) | version history may exist but API access limited; treat as no | yes (versions) | depends on server |
| immutable_objects | yes (create-if-absent) | yes (create distinct filenames) | yes (create distinct file ids) | yes (create files; overwrite only head) |
| batch_operations | no | no | limited | no |
| remote_locking | no | no | no | server-dependent; not relied on |
| max_object_bytes | filesystem bound (configurable cap, e.g. 50 MiB) | Gist per-file limits (small; chunking applies; exact limits validated in G9) | simple-upload ~5 MiB; resumable uploads supported for larger files (adapter re-verified in G9); chunking applies | server/config bound |

Implementation notes:

- Gist lacks reliable compare-and-swap and is a small multi-file store; only per-device immutable
  files plus each device's own `head.enc` are written, so no cross-device CAS is required. The head
  replace race is resolved because only the owning device writes its own head; interrupted head
  updates are validated by AEAD and readers use a previously valid generation/retry. Exact Gist
  revision/ETag behavior must be verified during G8/G9 and the capability table/known limitations
  updated with measured behavior.
- Drive and Gist file-count/size/request-rate limits enforce chunking and backoff; manifests can
  be chunked per sync protocol.
- No provider emulates missing conditional write with a read-modify-write claim. The engine's
  design (per-device heads, immutable objects) is safe without CAS; capability flags are used only
  for optional diagnostics/precondition errors and are not assumed.

## 7. Rate Limiting, Retries, and Limits

- Retry policy owned by the engine (not hidden inside provider calls) with exponential backoff,
  jitter, `Retry-After`/`retry_after_secs` support, and max attempts; cancellable via token.
- Retries only idempotent/safe operations: `get`, `list`, `health_check`, immutable `put` with
  same bytes, and `put` with provider preconditions on retry; head replace retries re-verify
  current head/revision first where capability permits.
- Provider enforces caller-supplied maximum download size before buffering; larger unexpected
  bytes return `TooLarge` and are not loaded into memory.
- Listing results bounded (e.g. max 10k entries per prefix) with engine pagination/error on
  overflow; response bodies truncated/validated.
- All network requests have connect/read timeouts and total operation deadlines; TLS validation on
  by default (no opt-out; localhost WebDAV encryption warning exception only).
- HTTP redirects: no credential forwarding across origins; max redirects bounded; OAuth endpoints
  pinned to provider hosts.

## 8. Security Requirements

- Treat remote bytes as hostile: size bounds, JSON parse bounds, AEAD/AAD validation, hash checks
  before use; never deserialize remote data into executable/code paths.
- Object keys are validated/URL-safe; path traversal in local-folder/WebDAV keys is rejected;
  provider must canonicalize and confine writes under configured root.
- Local folder provider: writes within configured root only; no symlink following outside root
  when creating/replacing files (use safe create/rename, verify canonical parent); recommend
  restrictive permissions (0700/0600) on created dirs/files.
- Provider logs (debug) omit payloads and tokens; errors sanitize URLs that may embed tokens
  (never put tokens in query strings where avoidable; redact signed URLs).
- TLS required for all remote providers; certificate validation not disabled. OAuth uses PKCE and
  state validation; tokens have minimal scope.
- No plaintext metadata in keys: object ids are random UUIDs/types only; paths contain no
  hostnames/usernames.
- Provider responses cannot instruct the engine to execute/write outside the sync namespace;
  schema/format validation is mandatory in the engine.

## 9. Provider Registry and Configuration

- Registry maps `kind` → constructor; each provider descriptor declares display name, config schema
  (non-secret keys), required auth method, supported capability probe, and docs link.
- Config record `sync_providers`: `id`, `kind`, `name`, non-secret settings (e.g., `folder_path`,
  `gist_id`, `drive_folder_id`, `webdav_url`, `webdav_username`), auth reference (`vault` record id),
  enabled flag, sync category settings, created/updated timestamps. Validated per kind at API
  boundary.
- Multiple providers may be configured; sync runs per provider serialized; each stores its own
  local checkpoint per protocol §8. Provider migration = configure target provider, run full
  verified push/sync, verify, then retire old provider; documented in UI/CLI.
- Adding a provider never requires schema changes to the sync engine; reserved kinds remain
  unimplemented until a task adds adapter + contract tests + docs.

## 10. Contract Test Suite (Required for Every Provider)

All provider implementations run the same contract suite against a fixture/mock or local sandbox:

1. `info`/`capabilities` sanity; unsupported optional operations return `Unsupported`, not fake
   success.
2. Health check success and auth-failure classification.
3. Put/get/list round-trip for small and near-limit objects; binary bytes; empty objects if
   allowed; max-size rejection without partial write.
4. Namespace isolation and path/prefix handling (special characters, nested prefixes cannot
   escape root).
5. Missing `get`/`delete` idempotence; listing empty prefix.
6. Preconditions when declared supported (`IfAbsent`/`IfRevision`) and honest behavior when not
   supported.
7. Network interruption/partial upload/corrupted bytes/rate-limit/timeout injected via mock;
   retry classification (retryable vs not).
8. Token/secret non-leakage in errors/logs; auth refresh flow with mock OAuth server (PKCE/state/
   expiry); no credential forwarding on cross-origin redirect.
9. Concurrent writers to distinct keys and same device head replacement; engine multi-device tests
   run against injected fault provider plus each provider's mapping semantics.
10. Bounded memory/response handling for oversized/malformed remote data.

Exact per-provider live-service tests are optional/manual and never run in normal CI with real
accounts; gated tests require explicit user-supplied throwaway accounts/tokens and are documented
in [../development/testing.md](../development/testing.md).

## 11. Out of Scope for v1

- Official hosted sync service (self-hosted sync servers may implement this interface later).
- Conflict-free replicated data types (CRDTs) or real-time multi-device collaboration.
- Provider-side server-side encryption/key management (all encryption is client-side).
- Storing vault backups, OAuth tokens, or device secrets in sync storage.
