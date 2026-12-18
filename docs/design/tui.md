# TUI Design

## 1. Goals

The TUI is a first-class daily-use interface built with Ratatui and Crossterm. It must be usable
on ordinary terminal sizes (minimum 80×24), require no mouse, restore terminal state reliably, and
share the daemon/core APIs with the graphical frontends.

## 2. Terminal State Safety

- Enter alternate screen, raw mode, and optional mouse capture through a single guard object.
- Install a panic hook that restores terminal modes/alternate screen/cursor before printing the
  panic message; normal exit restores via the guard.
- Handle SIGINT/SIGTERM/SIGHUP (Unix) and console close events gracefully; disconnect client
  without terminating daemon sessions.
- If attach/resume fails, restore terminal state and print a clear error with non-zero exit code.
- Never print secrets or terminal content to stderr on crash; diagnostics are redacted.

## 3. Layout

```text
┌ Tabs: [prod-web-1] [db-2*]                                      workspace ┐
├────────────────┬─────────────────────────────────────────────────────────┤
│ Hosts / Search │ Terminal pane (focused)                                 │
│ ▾ Production   │                                                         │
│   web-1        │  $ █                                                    │
│   db-2         │                                                         │
│ ▸ Staging      │                                                         │
│                │                                                         │
├────────────────┴─────────────────────────────────────────────────────────┤
│ STATUS: Connected | vault: locked | sync: ok | sessions: 2 | F1 help    │
└──────────────────────────────────────────────────────────────────────────┘
```

- Top tab bar with session/workspace tabs; active tab highlighted with accent and marker.
- Optional left sidebar (host tree/search/groups/tags) collapsible (`leader b`); below 100 columns
  it collapses automatically and can be opened as an overlay.
- Main area supports horizontal/vertical splits via pane tree (similar model to workspace)
  within the active workspace; terminal panes and auxiliary panes (SFTP, snippets, sync, logs,
  connection info) can share splits.
- Bottom status bar shows connection state, input ownership/observer indicator, vault lock state,
  sync summary, session count, and hints.
- Minimum supported size 80×24; below minimum, show a centered message with required size instead
  of broken layout.

## 4. Screens and Overlays

| Screen/Overlay | Contents |
| --- | --- |
| Hosts browser (sidebar/full screen) | Search, group tree, tags/favorites, host detail, connect, edit/delete, import summary |
| Host editor | Form fields (name, hostname, port, username, group, tags, identity, profile), validation inline, identity selection |
| Sessions manager | List active sessions (state, host, attachments, owner), attach/detach/terminate, ownership transfer |
| Terminal pane | Emulated terminal (tui-term/vt100) with theme palette, scrollback/search mode, observer indicator |
| Vault | Status/unlock/init wizard, change password, recovery key display with confirmation, backup/restore dialogs, key rotation |
| Sync | Providers list/status, configure local folder/Gist/Drive/WebDAV (secret inputs masked), run/pull/push, conflicts list/resolve, device enrollment |
| SFTP | Two-pane local/remote browser (basic), upload/download queue, confirm delete/overwrite |
| Snippets | Groups/tags/search, preview, insert vs execute confirmation |
| Settings | Theme selection, keybindings view/edit (basic), auto-lock, host-key policy, daemon info |
| Logs/Notifications | Recent non-secret app notifications and errors |
| Command palette | Fuzzy actions with shortcut hints, keyboard navigation |
| Prompts/dialogs | Host key fingerprint decision, password/passphrase input, keyboard-interactive prompts, approvals (extension/nxa) |

All dialog inputs are masked where sensitive; host-key prompts show full SHA-256 fingerprint and
old/new values on mismatch with Cancel default.

## 5. Keyboard Model

The terminal pane forwards almost all keys to the remote shell. Application commands use a
**leader prefix**, default `Ctrl-Space` (configurable; press leader twice to send the leader key
itself to the shell). When focus is on a non-terminal pane, navigation keys operate the TUI
directly.

Default bindings (configurable):

| Context | Key | Action |
| --- | --- | --- |
| Global (leader then) | `?` | Help / keybinding cheat sheet |
| Global | `p` | Command palette |
| Global | `h` | Toggle/focus hosts sidebar |
| Global | `s` | Sessions manager |
| Global | `v` | Vault menu |
| Global | `y` | Sync menu |
| Global | `f` | SFTP browser (for active session) |
| Global | `n` | New session (host picker) |
| Global | `t` | New tab |
| Global | `w` | Close focused pane/tab (confirm if session active) |
| Global | `b` | Toggle sidebar |
| Global | `q` | Quit TUI (sessions keep running in daemon) |
| Global | `1`–`9` | Switch tab |
| Global | arrows / `h j k l` | Move focus between panes |
| Global | `x` | Toggle observer/input ownership prompt |
| Terminal pane | `leader [` | Enter scrollback/search mode |
| Terminal pane | `leader c` | Copy mode/selection (copy to clipboard where supported) |
| Non-terminal lists | arrows/`j k`, Enter, Esc, `/` | Navigate, select, cancel, search |

- The leader prefix is shown in status bar hints; if a user configures a prefix that conflicts
  with their shell usage, they can change it in settings.
- Mouse capture is disabled by default; an option enables click/scroll support using Crossterm
  mouse events, with keyboard equivalents always available.
- Keybindings are managed in the same keybinding schema as the graphical UI where applicable,
  with TUI-specific context labels.

## 6. Terminal Rendering

- Emulation: `tui-term` rendering a `vt100` screen (or justified alternative) with ANSI/256/true
  color mapped to the active terminal theme palette (true color passed through when terminal
  supports it; detect via COLORTERM/terminfo hints, configurable).
- Unicode width handling for CJK/wide characters via Unicode width-aware cell rendering; combining
  characters handled as the emulator supports; document emulator limitations.
- Scrollback stored in emulator/terminal pane with configured bounded lines; search mode scans
  retained buffer.
- Rendering efficiency: batch bytes into emulator, throttle redraws (dirty flag), avoid full
  redraw per chunk; large output must not freeze input for long.
- Escape safety: the TUI layer must not interpret remote escape sequences as commands or write
  files; unsupported/dangerous sequences are ignored by the emulator; clipboard (OSC 52) remains
  disabled by default with the same restrictions as GUI.
- Copy/paste: terminal selection copies via clipboard integration where available (OS clipboard
  tools such as pbcopy/xclip/wl-copy; OSC 52 clipboard writes remain disabled by default for the
  same security reasons as the GUI) and bracketed paste sends pasted text as input; paste is only
  sent when this attachment is the input owner.

## 7. Theming

- TUI supports at least built-in dark/light themes matching Signal Grid palette tokens (mapped to
  16/256 colors with true color where supported).
- Component styles (borders, focus, selected, status bar, dialogs, error/warning) derive from theme
  tokens; no hardcoded colors scattered in widgets.
- Terminal colors follow the terminal theme; app chrome follows application theme.
- Theme import validation from config/theme files; unsupported capabilities degrade gracefully to
  256-color approximations.

## 8. Vault and Security UX

- Vault locked state shown in status bar; secret actions prompt unlock.
- Password inputs masked; no password in shell history or command args.
- Recovery key displayed in a modal with explicit "I have saved it" confirmation; never written to
  terminal scrollback after dismissal where avoidable (clear screen/redraw).
- Host key, destructive, and approval dialogs mirror GUI wording and defaults (Cancel/Deny
  default).

## 9. Notifications and Errors

- Non-blocking toast area above status bar for info/success; errors shown as dismissible banners
  with stable error code and hint; approval prompts are modal and require explicit choice.
- Background operation progress (sync/transfer/key rotation) shown in status/notification area and
  dedicated panels; closing panel doesn't cancel daemon work unless configured.

## 10. Testing

- Snapshot/unit tests for layout calculation at 80×24, 100×30, 160×48 and after resize.
- Input routing tests: terminal focus vs non-terminal focus, leader prefix, double-leader literal.
- Panic hook/terminal restore integration test (subprocess with pseudo-terminal where feasible).
- Render tests using Ratatui test backend for screens/dialogs; escape-safety fixtures.
- E2E pseudo-terminal tests with a test daemon for basic host/connect/vault/sync flows where
  practical.
