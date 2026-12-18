# 0002 — SQLite + SQLx Local Storage, Not Synced as a File

- **Status:** Accepted

## Context

messh stores structured local data (hosts, identities, known hosts, settings, sessions metadata,
sync state, conflicts, audit records). Data must be transactional, migratable, corruption-aware,
and safe for concurrent daemon access. Synchronization must work across devices and storage
providers without shipping one mutable database file.

## Decision

- Use SQLite as the single local structured store, accessed through SQLx with versioned SQL
  migrations under the store crate. Enable WAL, foreign keys, and busy timeouts as documented.
- Secret-bearing values are stored only as encrypted vault records; the database never contains
  plaintext private keys/passwords/tokens. Record metadata used for selective encryption includes
  type, schema version, and `key_generation`.
- Local DB schema/version is independent from sync envelopes. Synchronization operates on
  application entities through a versioned encrypted object/manifest protocol, never by copying or
  merging the SQLite file.
- Data locations follow OS conventions with portable `MESSH_HOME` override and separate
  data/config/cache/log/runtime/credential areas (ADR 0009).

## Consequences

- Transactions/migrations provide reliable local updates; SQLx compile-time/runtime query checks
  and migration fixtures become required test assets.
- Sync protocol requires entity serialization, revisions, conflict records, and checkpoints
  separate from relational storage; duplicate representation is intentional.
- Backup/recovery must back up the database and vault envelope consistently; corruption detection
  and recovery guidance are required features.
- Alternative considered: encrypted JSON files per entity (rejected: harder transactions/indexing/
  concurrency), syncing SQLite directly (rejected by requirements and unsafe with concurrent
  devices/providers).
