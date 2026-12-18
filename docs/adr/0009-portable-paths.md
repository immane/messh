# 0009 — OS-Conventional Paths with Portable `MESSH_HOME`

- **Status:** Accepted

## Context

Applications must store data in OS-appropriate directories without assuming a fixed home layout,
and support portable configuration where practical. Data must be separated into application data,
user configuration, encrypted credentials, logs, cache, runtime sockets, and temporary files.

## Decision

- Use platform directories (via `directories`/platform APIs) for default per-user locations:
  data (database), config, credentials/vault, cache, logs, runtime (sockets/pipes/tokens), and
  temporary files, separated in accordance with `docs/architecture/cross-platform.md` and
  `docs/specifications/configuration.md`.
- Provide a portable mode selected by `MESSH_HOME` (environment variable or explicit CLI option)
  that relocates all messh data/config/cache/runtime beneath that root while preserving the same
  subdirectory structure; portable mode avoids writing outside the root except OS-required temp
  files and explicitly user-selected paths (backup/export/native dialogs).
- Never hardcode `~/.ssh`, `~/.config`, or a fixed home directory. OS SSH agent/keychain use is
  optional integration; failures degrade gracefully with clear instructions.
- Runtime directory permissions restricted to the owner (0700 dirs, 0600 sockets/token/secret
  files where applicable); runtime sockets are not shared between users.
- Path resolution and directory creation are centralized in one platform module and tested for
  platform overrides in CI where possible.

## Consequences

- Users can run isolated/portable instances (tests, USB/portable use, multiple profiles) via
  `MESSH_HOME`; tests use temp roots to avoid touching real data.
- Platform-specific path quirks (macOS/Linux/Windows) are isolated; CI/tests must verify
  permission behavior per OS where supported.
- Alternative considered: single fixed `~/.messh` directory (rejected: violates OS conventions and
  portable separation requirements); storing config in DB only (rejected: portability and pre-vault
  configuration need files).
