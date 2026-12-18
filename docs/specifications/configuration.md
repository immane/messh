# Configuration Specification

## 1. Configuration Sources and Precedence

From highest to lowest precedence:

1. Command-line flags (only documented non-secret options).
2. Environment variables (table below).
3. User configuration file `config.toml`.
4. Built-in defaults.

Secrets are never accepted via flags, environment variables, or `config.toml`. Credentials live in
the vault, OS agent/keychain, or interactive TTY prompts.

Configuration syntax: TOML, UTF-8, validated against a versioned schema. Unknown keys produce
warnings (not fatal) with file/line context; invalid values/types are fatal with actionable errors.
`config_version` is optional at root (default 1); unknown newer major versions fail safely.

## 2. Paths

Resolved by the core path module. See [../architecture/cross-platform.md](../architecture/cross-platform.md)
for the platform table. Summary:

| Purpose | macOS | Linux | Windows |
| --- | --- | --- | --- |
| Config dir | `~/Library/Application Support/dev.messh.messh` | `$XDG_CONFIG_HOME/messh` | `%APPDATA%\messh\messh` |
| Data dir | same as config dir (or `~/Library/Application Support/dev.messh.messh/data`? Use app support root for data) | `$XDG_DATA_HOME/messh` | `%LOCALAPPDATA%\messh\messh` |
| Cache dir | `~/Library/Caches/dev.messh.messh` | `$XDG_CACHE_HOME/messh` | `%LOCALAPPDATA%\messh\messh\cache` |
| Log dir | `~/Library/Logs/dev.messh.messh` | `$XDG_STATE_HOME/messh/logs` | `%LOCALAPPDATA%\messh\messh\logs` |
| Runtime dir | `$TMPDIR/messh-<uid>` (0700) | `$XDG_RUNTIME_DIR/messh` | named pipe (no dir) |

Environment overrides:

| Variable | Meaning |
| --- | --- |
| `MESSH_HOME` | Portable root; maps config/data/cache/log/runtime beneath it and disables OS-default locations |
| `MESSH_CONFIG_DIR` | Override config dir |
| `MESSH_DATA_DIR` | Override data dir |
| `MESSH_CACHE_DIR` | Override cache dir |
| `MESSH_LOG_DIR` | Override log dir |
| `MESSH_RUNTIME_DIR` | Override runtime dir |
| `MESSH_DAEMON_SOCKET` | Override daemon socket/pipe path |
| `MESSH_LOG` | Tracing filter (for example `info`, `debug`, `messh_core=debug`); never enables secret logging |
| `MESSH_LOG_FORMAT` | `text` or `json` |
| `MESSH_WEB_BIND` | Non-persistent override for loopback bind (remote bind requires config + auth) |
| `MESSH_EMBEDDED` | Force embedded mode for CLI where supported (`1`) |

Portable layout under `MESSH_HOME`: `config/config.toml`, `data/state.db`, `data/vault.mvh`,
`cache/`, `logs/`, `runtime/daemon.sock|token`.

Permissions: on Unix create directories 0700 and secret-bearing files 0600; refuse to use a
directory owned by another user; avoid following symlinks when creating sensitive files.

## 3. Default `config.toml`

```toml
config_version = 1

[general]
language = "en"                    # en; zh-Hans/zh-Hant/ja reserved
check_for_updates = false          # no network calls by default
telemetry = false                  # not implemented; must remain false
confirm_destructive_actions = true

[terminal]
default_terminal_type = "xterm-256color"
default_cols = 120
default_rows = 32
scrollback_lines = 10000           # 0..200000
session_buffer_bytes = 4194304     # 256 KiB..64 MiB
attachment_credit_bytes = 2097152  # 64 KiB..16 MiB
bell = "off"                       # off | visual | audio
copy_on_select = false
allow_osc52_clipboard = false      # opt-in, documented warning
allow_mouse_reporting = true
allow_hyperlinks = true            # scheme allowlist still enforced
font_family = ""                   # empty = UI default monospace stack
font_size = 13
font_weight = 400
line_height = 1.2
letter_spacing = 0
cursor_style = "block"             # block | underline | bar
cursor_blink = false
theme = "messh-dark"               # terminal theme id

[appearance]
theme = "messh-dark"               # application theme id
density = "compact"                # compact | comfortable
sidebar_visible = true
status_bar_visible = true
reduced_motion = false             # also honors OS setting

[security]
host_key_policy = "ask"            # ask | strict | accept-new
auto_lock_minutes = 15             # 0 = lock only explicitly/on suspend
keychain_unlock = false
agent_forwarding_default = false
max_failed_unlock_attempts_policy = "backoff"
allow_private_key_export = true    # still requires explicit confirmation when true

[daemon]
auto_start = true                  # desktop/TUI may start a daemon
idle_shutdown_minutes = 0          # 0 = run until explicit stop
max_sessions = 64                  # 1..512
max_attachments_per_session = 8
keepalive_interval_secs = 30       # 0 disables (documented risk)
connect_timeout_secs = 15
auth_timeout_secs = 30
shutdown_timeout_secs = 5

[web]
enabled_default = false            # `messh web` enables for that invocation
bind = "127.0.0.1"
port = 0                           # 0 = ephemeral loopback port
remote_access = false              # requires explicit TLS + app auth config
bootstrap_token_ttl_secs = 60
session_idle_minutes = 30
session_absolute_hours = 12
# remote_auth_token_hash = ""      # required when remote_access = true (never plaintext)
# allowed_origins = []             # required for remote hostnames
# trust_proxy_headers = false      # only with trusted reverse proxy

[sync]
enabled = false
auto_sync_interval_minutes = 0     # 0 = manual/on-change only
tombstone_retention_days = 90
max_concurrent_transfers = 4
chunk_size_bytes = 524288          # provider size limits may lower this
default_provider_id = ""

[logging]
level = "info"                     # error|warn|info|debug|trace
format = "text"                    # text|json
max_file_size_mb = 10
retention_files = 5
# Terminal content and secrets are never logged; stream debug logging is separate opt-in.

[extensions]
enabled = true
auto_start_enabled = false         # executable extensions require explicit enable
max_active = 16
max_message_bytes = 1048576
request_timeout_secs = 30

[git]
# unused; no git integration in initial scope

[shortcuts]
# Keybinding overrides are stored as action = "Chord" strings, e.g.:
# "command_palette" = "Ctrl+Shift+P"
```

Notes:

- Effective config is merged with defaults; the API exposes the effective non-secret settings and
  the config file path.
- Theme files and keybinding overrides may also be stored as managed entities in the DB; DB themes
  imported by user have precedence for selection but `config.toml` remains the bootstrap source.
- Configuration export is non-sensitive; no vault records are included.

## 4. Theme and Workspace Files

- Import/export formats: theme JSON (`format: "messh-theme", version: 1`), workspace JSON
  (`format: "messh-workspace", version: 1`).
- Imported files are schema-validated with size limits (for example 1 MiB) and no executable
  content/JS. See [../design/customization.md](../design/customization.md) and
  [workspace-format.md](workspace-format.md).
- Files may be imported via CLI/UI; paths are user-selected, no automatic execution of file content.

## 5. Validation Rules

- Ports 1–65535; dimensions positive and bounded; timeouts positive and bounded.
- `host_key_policy` must be one of the three allowed values; there is no "off".
- `telemetry` must remain false in the initial product; enabling fails validation as unsupported.
- `web.bind` non-loopback address with `remote_access = false` is rejected.
  `remote_access = true` requires TLS/auth configuration (at least auth token hash and allowed
  origins); server refuses to start insecurely with a clear error.
- `security.auto_lock_minutes` 0–1440; `daemon.max_sessions` 1–512; buffer/credit bounds as
  annotated.
- Unknown enum values or types fail with file/line context.

## 6. Environment-Specific Notes

- `SSH_AUTH_SOCK` is read from the environment for agent identities when used by CLI/TUI/daemon;
  the daemon captures its startup environment and documentation explains that GUI-launched daemons
  may need explicit agent configuration.
- `http_proxy`/`https_proxy`/`no_proxy` may be honored by provider HTTP clients only for provider
  endpoints; SSH connections do not use HTTP proxies (ProxyCommand/backend future feature).
- No configuration is read from the working directory implicitly (prevents untrusted config
  injection); `MESSH_HOME` or explicit `--config` path is required for portable/testing setups.

## 7. `messh doctor` Configuration Checks

`messh doctor` validates: directory existence/permissions, config parse errors, effective settings,
vault header validity, SQLite integrity, daemon socket/token permissions, port availability,
platform keychain/agent availability, and prints redacted diagnostics suitable for issue reports.
It never prints secrets or vault record contents.
