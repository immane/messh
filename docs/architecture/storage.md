# Local Storage

## 1. Overview

Structured local data uses SQLite via SQLx. Sensitive values are stored only as encrypted records
produced by the vault subsystem. The concrete schema is defined in
[../specifications/data-model.md](../specifications/data-model.md).

## 2. Files and Directories

Resolved by core paths (see [../specifications/configuration.md](../specifications/configuration.md)):

| Data | Location (relative to data dir unless noted) | Permissions |
| --- | --- | --- |
| SQLite database | `state.db` (WAL `state.db-wal`, `state.db-shm`) | 0600 (Unix), user-only ACL |
| Vault header/key wrap | `vault.mvh` | 0600 |
| Config | config dir `config.toml` | 0600 recommended (contains no secrets) |
| Logs | log dir `messh.log*` (rotated) | 0600 |
| Cache | cache dir `cache/` | user-only |
| Runtime | runtime dir `daemon.sock`, `daemon.token`, `daemon.pid`/lock | dir 0700, files 0600 |
| Sync cache | data dir `sync-cache/` (ephemeral downloaded ciphertext metadata) | user-only |
| Backups | user-selected path (default suggestion in data dir `backups/`) | 0600 |

Separate directories for application data, user configuration, encrypted credentials, logs, cache,
runtime sockets, and temporary files are mandatory.

Portable mode (`MESSH_HOME` set): all of the above map under that root (`config/`, `data/`,
`cache/`, `runtime/`, `logs/`) with the same permission expectations.

## 3. SQLite Configuration

- WAL journal mode for concurrent readers and a single writer; `PRAGMA foreign_keys = ON`;
  `busy_timeout` (for example 5000 ms).
- Connection pool bounded (for example 1 writer + small reader pool). Writes use transactions and
  short critical sections; long network/SSH work never occurs inside a transaction.
- Synchronous mode `NORMAL` in WAL is acceptable for local app data; backup/export must checkpoint
  WAL so the backup contains a consistent snapshot.
- Corruption handling: on open, `PRAGMA quick_check`/`integrity_check` on demand via `messh doctor`
  and after unexpected open errors. On corruption, never delete the database automatically; move
  aside with a timestamp, attempt `sqlite3` recovery guidance, and allow restore from backup.

## 4. Migrations

- Schema version stored in `schema_migrations` and `PRAGMA user_version`.
- Migrations run sequentially in a transaction at startup; failure rolls back and refuses to start
  with the database untouched (or restores pre-migration backup if configured).
- Migrations are forward-only and backward-compatible where practical:
  - additive columns/tables preferred;
  - destructive changes require an explicit migration step with data copy and verification;
  - migration tests use fixtures from every prior schema version.
- Application refuses to open a database with a newer schema version and tells the user to upgrade
  rather than downgrading data.

## 5. Secret Separation

- Plaintext secrets (passwords, private keys, passphrases, recovery keys, OAuth tokens/refresh
  tokens, sync provider secrets) MUST NOT exist in hosts, identities, settings, provider config, or
  logs.
- Secret material is stored in `vault_records` as AEAD ciphertext with nonce, record type, revision,
  and AAD-bound metadata. `vault_records` stores no plaintext secret fields.
- Identity/host rows reference records by `vault_record_id` or opaque metadata. Frontend APIs return
  only masked metadata (for example key fingerprint, algorithm, comment, created time).
- Provider OAuth tokens are secret records referenced by provider configuration rows; refresh tokens
  never appear in API responses, logs, or sync exports as plaintext (sync encryption protects them
  anyway, but OAuth tokens are excluded from sync by default).

## 6. Revision and Tombstone Model

- Syncable records have `revision` (opaque UUIDv7-based revision id), `created_at`, `updated_at`,
  and `deleted_at` (soft delete tombstone).
- Updates create a new revision id in the same transaction as the content change.
- Hard deletion happens only through garbage collection after tombstone retention or explicit purge;
  local purge requires confirmation.
- Referential integrity: foreign keys prevent dangling references; deleting a group moves or
  detaches hosts per documented rule rather than cascading host deletion silently. Host deletion
  with active sessions is allowed for future connections; existing sessions keep their snapshot.

## 7. Transactions and Concurrency

- Unit-of-work repositories expose transactional operations. Multi-table changes (host + tags +
  revision, conflict resolution, vault key rotation) commit atomically.
- Key rotation: re-encrypting records requires a coordinated state marker so a crash mid-rotation
  can be resumed or rolled back safely. Procedure:
  1. Write new vault header generation with both old and new wrapped keys? No — design uses a
     rotation journal: new VMK generated, records re-encrypted into new rows tagged with generation
     in a transaction per batch, and only after all records succeed is the vault header updated
     atomically and old records purged. If interrupted, the old header still decrypts old records,
     and unfinished new rows are discarded on next startup. (Records tagged by key generation.)
- Database lock contention between embedded CLI and daemon: WAL + busy timeout; CLI mutations are
  serialized through a short transaction. When a daemon is running, CLI proxies through it unless
  explicitly embedded.

## 8. Backup and Restore

- `messh vault backup` produces an encrypted backup archive containing a consistent logical export
  of syncable records (including encrypted vault records and vault header metadata) plus
  non-sensitive configuration, encrypted with a user-provided backup passphrase (Argon2id +
  XChaCha20-Poly1305, fresh salt/nonce).
- Backup creation checkpoints WAL or uses a consistent read transaction so the snapshot is
  atomic from the reader perspective.
- Restore verifies archive format/version, decrypts, validates schema, and writes through normal
  migrations into a new or confirmed-replaced local state. Existing data is backed up aside first.
- Raw `state.db` copy is not the supported backup path because secrets are encrypted with the vault
  key and consistency/WAL requirements are easy to get wrong; documentation explains why.

## 9. Corruption and Recovery

- AEAD failure when decrypting a vault record indicates corruption or wrong key; core reports
  `vault_record_corrupted` with record id/type and continues serving unaffected records where safe.
- Vault header corruption (invalid JSON/structure/version) returns `vault_corrupted` with guidance
  to restore `vault.mvh` from backup; messh never rewrites or truncates an unreadable vault file.
- SQLite corruption guidance: run `messh doctor`, back up files, use SQLite recovery tooling; sync
  can restore non-secret records from remote encrypted objects only if the vault key is available.
- Backups and restores are themselves verified by round-trip tests including wrong password,
  truncated file, and tampered ciphertext.

## 10. Cleanup and Retention

- Session output is in memory only. Temporary SFTP upload files are cleaned best-effort; local
  temporary files use the OS temp dir or data `tmp/` with 0600.
- Sync tombstones are retained per configured retention (default 90 days) before GC; GC only removes
  objects/tombstones when all known device heads no longer reference them and a compacted snapshot
  exists (see sync protocol).
- Audit log retention configurable (default 90 days or size-bounded); audit entries contain no
  secrets. Log rotation bounds disk usage.
