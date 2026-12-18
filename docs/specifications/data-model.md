# Data Model Specification

## 1. Conventions

- Database: SQLite (`state.db`) accessed through SQLx. See
  [../architecture/storage.md](../architecture/storage.md).
- IDs: UUIDv7 stored as lowercase hyphens text (`TEXT`). Human-facing names are separate fields.
- Timestamps: integer Unix milliseconds UTC (`INTEGER`) in SQLite; RFC 3339 UTC strings in APIs.
- Revisions: opaque revision identifier text (UUIDv7-derived) generated on every syncable change.
- Soft deletion/tombstones: `deleted_at INTEGER NULL` on syncable tables; active rows have NULL.
- Secrets: never stored in plaintext columns. Only `vault_records.ciphertext` contains encrypted
  secret material; other tables reference `vault_record_id` or opaque handles.
- Foreign keys enforced (`PRAGMA foreign_keys = ON`). Deletion behavior is explicit per relation:
  restrict/cascade as documented; syncable entities use tombstones rather than cascade deletion of
  credentials.
- JSON columns are validated UTF-8 objects with a schema version inside where the shape may evolve;
  unknown fields are preserved only when documented.
- A schema version is stored in `schema_migrations` and `PRAGMA user_version`; migrations are
  forward-only and tested from fixtures of every prior version.

## 2. Schema Overview

```sql
-- Migration tracking
CREATE TABLE schema_migrations (
  version INTEGER PRIMARY KEY,
  applied_at INTEGER NOT NULL,
  checksum TEXT NOT NULL
);

-- Local non-sensitive settings (key -> JSON value)
CREATE TABLE settings (
  key TEXT PRIMARY KEY,
  value_json TEXT NOT NULL,
  updated_at INTEGER NOT NULL
);

-- Host groups (nested)
CREATE TABLE host_groups (
  id TEXT PRIMARY KEY,
  parent_id TEXT REFERENCES host_groups(id) ON DELETE RESTRICT,
  name TEXT NOT NULL,
  sort_order INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);
CREATE INDEX idx_host_groups_parent ON host_groups(parent_id);

-- Hosts
CREATE TABLE hosts (
  id TEXT PRIMARY KEY,
  host_group_id TEXT REFERENCES host_groups(id) ON DELETE SET NULL,
  name TEXT NOT NULL,
  hostname TEXT NOT NULL,
  port INTEGER NOT NULL DEFAULT 22 CHECK (port BETWEEN 1 AND 65535),
  username TEXT,
  identity_id TEXT REFERENCES identities(id) ON DELETE SET NULL,
  favorite INTEGER NOT NULL DEFAULT 0 CHECK (favorite IN (0,1)),
  icon TEXT,
  color TEXT,
  notes TEXT,
  connection_profile_json TEXT NOT NULL DEFAULT '{}',
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);
CREATE INDEX idx_hosts_group ON hosts(host_group_id);
CREATE INDEX idx_hosts_identity ON hosts(identity_id);
CREATE INDEX idx_hosts_name ON hosts(name);

-- Tags
CREATE TABLE tags (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  color TEXT,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);
CREATE UNIQUE INDEX idx_tags_active_name ON tags(name) WHERE deleted_at IS NULL;

CREATE TABLE host_tags (
  host_id TEXT NOT NULL REFERENCES hosts(id) ON DELETE CASCADE,
  tag_id TEXT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (host_id, tag_id)
);

-- Identities (metadata only; secrets in vault_records)
CREATE TABLE identities (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN
    ('password','private_key','private_key_encrypted','external_key_file','agent','hardware')),
  public_key TEXT,
  algorithm TEXT,
  fingerprint_sha256 TEXT,
  comment TEXT,
  key_source_json TEXT NOT NULL DEFAULT '{}', -- external path/hint, never secrets
  vault_record_id TEXT REFERENCES vault_records(id) ON DELETE SET NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);
CREATE INDEX idx_identities_vault_record ON identities(vault_record_id);

-- Encrypted vault records (AEAD ciphertext only)
CREATE TABLE vault_records (
  id TEXT PRIMARY KEY,
  record_type TEXT NOT NULL,
  schema_version INTEGER NOT NULL DEFAULT 1,
  key_generation INTEGER NOT NULL DEFAULT 1,
  nonce BLOB NOT NULL CHECK (length(nonce) = 24),
  ciphertext BLOB NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  deleted_at INTEGER
);
CREATE INDEX idx_vault_records_type ON vault_records(record_type);

-- Known hosts and trust history (security sensitive)
CREATE TABLE known_hosts (
  id TEXT PRIMARY KEY,
  hostname TEXT NOT NULL,
  port INTEGER NOT NULL DEFAULT 22 CHECK (port BETWEEN 1 AND 65535),
  key_type TEXT NOT NULL,
  public_key TEXT NOT NULL,
  fingerprint_sha256 TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'trusted' CHECK (status IN ('trusted','revoked','replaced')),
  source TEXT NOT NULL CHECK (source IN ('user_prompt','import','tofu','sync')),
  first_seen_at INTEGER NOT NULL,
  last_seen_at INTEGER NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);
CREATE UNIQUE INDEX idx_known_hosts_identity
  ON known_hosts(hostname, port, key_type, fingerprint_sha256);

CREATE TABLE known_host_events (
  id TEXT PRIMARY KEY,
  known_host_id TEXT REFERENCES known_hosts(id) ON DELETE SET NULL,
  hostname TEXT NOT NULL,
  port INTEGER NOT NULL,
  event_type TEXT NOT NULL CHECK (event_type IN
    ('trusted','rejected','mismatch','replaced','revoked','imported','synced')),
  old_fingerprint TEXT,
  new_fingerprint TEXT,
  actor_type TEXT NOT NULL,
  actor_id TEXT,
  created_at INTEGER NOT NULL
);

-- Snippets
CREATE TABLE snippets (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  body TEXT NOT NULL,
  favorite INTEGER NOT NULL DEFAULT 0 CHECK (favorite IN (0,1)),
  host_id TEXT REFERENCES hosts(id) ON DELETE SET NULL, -- NULL = global snippet
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);

CREATE TABLE snippet_tags (
  snippet_id TEXT NOT NULL REFERENCES snippets(id) ON DELETE CASCADE,
  tag_id TEXT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (snippet_id, tag_id)
);

-- Port forwarding profiles
CREATE TABLE port_forward_profiles (
  id TEXT PRIMARY KEY,
  host_id TEXT NOT NULL REFERENCES hosts(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN ('local','remote','dynamic')),
  bind_host TEXT NOT NULL DEFAULT '127.0.0.1',
  bind_port INTEGER NOT NULL CHECK (bind_port BETWEEN 1 AND 65535),
  target_host TEXT,
  target_port INTEGER CHECK (target_port IS NULL OR target_port BETWEEN 1 AND 65535),
  auto_start INTEGER NOT NULL DEFAULT 0 CHECK (auto_start IN (0,1)),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);

-- Workspaces
CREATE TABLE workspaces (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  format_version INTEGER NOT NULL,
  layout_json TEXT NOT NULL,
  is_active INTEGER NOT NULL DEFAULT 0 CHECK (is_active IN (0,1)),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);

-- Themes
CREATE TABLE themes (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN ('application','terminal')),
  format_version INTEGER NOT NULL,
  definition_json TEXT NOT NULL,
  builtin INTEGER NOT NULL DEFAULT 0 CHECK (builtin IN (0,1)),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);

-- Synchronization providers (secrets referenced, never stored here)
CREATE TABLE sync_providers (
  id TEXT PRIMARY KEY,
  kind TEXT NOT NULL CHECK (kind IN ('local_folder','github_gist','google_drive','webdav')),
  name TEXT NOT NULL,
  config_json TEXT NOT NULL, -- non-secret config (paths, gist id, folder id, base url, username)
  credential_record_id TEXT REFERENCES vault_records(id) ON DELETE SET NULL,
  enabled INTEGER NOT NULL DEFAULT 1 CHECK (enabled IN (0,1)),
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  revision TEXT NOT NULL,
  deleted_at INTEGER
);

CREATE TABLE sync_state (
  provider_id TEXT NOT NULL REFERENCES sync_providers(id) ON DELETE CASCADE,
  key TEXT NOT NULL,
  value_json TEXT NOT NULL,
  updated_at INTEGER NOT NULL,
  PRIMARY KEY (provider_id, key)
);

-- Local sync bookkeeping for entities
CREATE TABLE sync_objects (
  object_id TEXT PRIMARY KEY, -- e.g. "host:<uuid>", "identity:<uuid>"
  entity_type TEXT NOT NULL,
  entity_id TEXT NOT NULL,
  current_revision TEXT NOT NULL,
  synced_revision TEXT,
  dirty INTEGER NOT NULL DEFAULT 0 CHECK (dirty IN (0,1)),
  updated_at INTEGER NOT NULL
);

CREATE TABLE sync_conflicts (
  id TEXT PRIMARY KEY,
  provider_id TEXT REFERENCES sync_providers(id) ON DELETE SET NULL,
  object_id TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id TEXT,
  local_revision TEXT,
  remote_revision TEXT,
  base_revision TEXT,
  state TEXT NOT NULL DEFAULT 'open' CHECK (state IN ('open','resolved','dismissed')),
  details_json TEXT NOT NULL DEFAULT '{}',
  resolution_json TEXT,
  created_at INTEGER NOT NULL,
  resolved_at INTEGER
);

-- Devices (sync)
CREATE TABLE devices (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  is_local INTEGER NOT NULL DEFAULT 0 CHECK (is_local IN (0,1)),
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','removed')),
  created_at INTEGER NOT NULL,
  last_seen_at INTEGER,
  revision TEXT,
  deleted_at INTEGER
);

-- Extensions and permissions (device-local)
CREATE TABLE extensions (
  id TEXT PRIMARY KEY,
  version TEXT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN ('declarative','executable')),
  manifest_json TEXT NOT NULL,
  enabled INTEGER NOT NULL DEFAULT 0 CHECK (enabled IN (0,1)),
  status TEXT NOT NULL DEFAULT 'installed',
  last_error TEXT,
  installed_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE TABLE extension_permissions (
  id TEXT PRIMARY KEY,
  extension_id TEXT NOT NULL REFERENCES extensions(id) ON DELETE CASCADE,
  capability TEXT NOT NULL,
  scope_json TEXT NOT NULL DEFAULT '{}',
  autonomous INTEGER NOT NULL DEFAULT 0 CHECK (autonomous IN (0,1)),
  granted_at INTEGER NOT NULL,
  expires_at INTEGER,
  revoked_at INTEGER
);
CREATE INDEX idx_extension_permissions_ext ON extension_permissions(extension_id);

-- Append-only audit log (no secrets)
CREATE TABLE audit_log (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts INTEGER NOT NULL,
  actor_type TEXT NOT NULL CHECK (actor_type IN ('user','core','extension','nxa','system')),
  actor_id TEXT,
  action TEXT NOT NULL,
  target_type TEXT,
  target_id TEXT,
  result TEXT NOT NULL DEFAULT 'success',
  details_json TEXT NOT NULL DEFAULT '{}',
  correlation_id TEXT
);
CREATE INDEX idx_audit_log_ts ON audit_log(ts);
```

The exact SQL may be refined during implementation, but the entity semantics, secret separation,
revision/tombstone model, and security-sensitive fields in this specification are normative.

## 3. Entity Semantics

### Hosts and Groups

- `hosts.connection_profile_json` contains non-secret connection behavior: ordered auth method
  preferences/overrides, agent toggle, `agent_forwarding` (default false), terminal type/dimensions,
  keepalive/timeout overrides, proxy/jump settings (IDs not secrets), environment variables where
  allowed. It must never contain passwords, passphrases, private keys, or tokens.
- Hosts reference an identity; identity secrets stay in vault records. Per-host password overrides
  are represented by a separate identity or a vault record reference (`auth_override` fields allowed
  in profile only as references).
- Deleting a host group set `host_group_id = NULL` for member hosts (no cascade host deletion).
  Deleting a host with child port-forward profiles cascades those profiles locally after
  confirmation; sync tombstones propagate.
- `hostname` validation allows DNS names, IPv4, IPv6 literals (without or with brackets as
  specified in UI), rejects control characters/NUL/whitespace leading/trailing. Username validation
  rejects NUL/newlines.

### Identities

- `kind` determines allowed fields:
  - `password`: `vault_record_id` holds password/secret; no public key.
  - `private_key` / `private_key_encrypted`: public key/fingerprint/algorithm/comment set;
    `vault_record_id` holds private key and optional passphrase (separate record type or combined
    envelope with typed fields).
  - `external_key_file`: `key_source_json` stores local path reference/hint only; passphrase may be
    in vault; key file itself is not copied into the DB.
  - `agent`: metadata identifies agent key fingerprint/comment; no vault secret.
  - `hardware`: metadata identifies provider/key reference; no exportable secret.
- Hosts can only reference identities compatible with their auth profile; validation occurs at
  connection creation.

### Vault Records

- `record_type` is bound into AEAD AAD; examples: `host_password`, `identity_private_key`,
  `identity_passphrase`, `sync_provider_token`, `sync_provider_refresh_token`, `vault_metadata`.
- `revision` is included in AAD; updating a secret writes a new ciphertext and revision.
- `key_generation` supports vault key rotation journaling; only the current generation is served
  after rotation completes; old rows are purged after successful header swap.
- Decryption requires metadata columns (`id`, `record_type`, `revision`, `schema_version`, vault id)
  to construct AAD; modification of metadata causes authentication failure.

### Known Hosts

- A host/port may have multiple trusted key types. Status `replaced`/`revoked` entries preserve
  history but are not accepted for connection. `deleted_at` removes from active lookups (sync
  tombstone).
- Fingerprint format `SHA256:<base64-nopad>`, computed over the raw public key blob.

### Snippets

- Parameter placeholders use `{{name}}` syntax with definition metadata stored in the body/schema
  (parameters are literal template substitutions, never shell-evaluated by messh).
- `host_id` NULL means global; host-specific snippets appear only for that host unless browsed
  globally.
- Snippets never auto-execute; sync/import keeps them inert.

### Workspaces and Themes

- `layout_json` conforms to [workspace-format.md](workspace-format.md); `format_version` stored
  separately for validation/migration.
- Theme `definition_json` conforms to the theme schema in
  [../design/customization.md](../design/customization.md); built-in themes are seeded and
  protected from deletion (can be hidden/duplicated).

### Sync Metadata

- Every syncable entity has a corresponding `sync_objects` row tracking `current_revision`,
  `synced_revision`, and `dirty`.
- `sync_state` holds per-provider local state: trusted checkpoints (per remote device head
  digest/generation), last cursor/etag, backoff timestamps. It is never synchronized and contains no
  secrets.
- `sync_conflicts.details_json` stores non-secret summaries and both revisions; conflict copies are
  normal entities with names such as `<name> (conflict from <device>)`.

### Extensions and Permissions

- `manifest_json` is the validated manifest snapshot; executable extension entrypoints are not
  executed from synced DB data.
- Permission rows carry scope JSON (host ids/session ids/path prefixes), expiry, autonomous flag,
  and revocation timestamp. Revoked rows retained for audit until cleanup.
- Extension settings are stored in `settings` with key prefix `extension.<id>.` (non-sensitive
  only). Sensitive extension configuration must use a vault-backed capability/store (reserved).

### Audit Log

- Append-only insert model; core writes records; no UPDATE/DELETE except retention purge.
- `details_json` must be redacted by construction (typed redaction), never contain secret values.
- Sensitive actions that must be audited are listed in security documents (host-key overrides,
  vault operations, key export, extension grants/approvals, nxa actions, destructive SFTP).

## 4. Data Migration and Compatibility

- Adding a nullable column or new table is a minor schema migration.
- Changing the meaning of existing columns or removing data requires a migration script that
  preserves old values in a recoverable form until verification completes.
- Migration tests maintain fixture databases for each released schema version.
- Exports/backups include a schema/format version; restore applies migrations after validation.
- Downgrade is unsupported: newer schema versions fail safely with an explanatory error.
