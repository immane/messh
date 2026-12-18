# Desktop UI Design

## 1. Application Shell

Tauri 2 wraps the shared React frontend in a native window. Layout:

```text
+----------------------------------------------------------------------+
| Native title bar (platform convention)                               |
+----+-------------------+---------------------------------------------+
|Rail| Sidebar           | Workspace (Dockview panels)                 |
|    | Hosts / Search    | +-----------------------------------------+ |
|    | Groups / Tags     | | Tabs: terminal-1 | terminal-2           | |
|    |                   | |                                         | |
|    |                   | |  xterm.js terminal                      | |
|    |                   | |                                         | |
|    |                   | +-----------------------------------------+ |
|    |                   | | SFTP browser / other panels             | |
+----+-------------------+---------------------------------------------+
| Status bar: connection | vault | sync | sessions | extensions       |
+----------------------------------------------------------------------+
```

- Left activity rail (40 px) switches primary surfaces: Hosts/Sessions, SFTP, Snippets, Sync,
  Extensions, Settings. The sidebar (280 px default, resizable, collapsible) shows host tree or
  context content.
- The main area is the customizable docking workspace. Terminal panels are central.
- Bottom status bar shows active session connection state, vault lock state, sync status, session
  count, extension/approval indicators. Clicking opens relevant panel/status dialog.
- Native window behavior: closing the window disconnects the frontend while the daemon and
  daemon-owned sessions keep running. App quit stops the frontend only; if sessions are active the
  user is informed that sessions continue in the daemon and can stop them explicitly (or the Quit
  action lists the active count and offers "Keep sessions running" as the default).
- Tray/menu bar (optional, platform-permitting) offers Show, New Terminal, Lock Vault, Quit.

## 2. Primary Screens

### 2.1 Hosts

- Tree/list of groups/tags/favorites/recent; search box with keyboard shortcut (`Ctrl/Cmd+P` opens
  command palette; `/` or `Ctrl/Cmd+K` focuses host search within Hosts surface).
- Host row: name, hostname/username, tags, identity indicator, favorite star, connection state if
  active. Context menu: Connect, Open in new tab/split, Edit, Duplicate, Copy hostname, Delete.
- Double-click/Enter connects; connection opens terminal panel in workspace; errors/toasts show
  typed details; unknown host key opens HostKeyPrompt dialog.
- Host editor form (drawer or dialog): Basic (name, hostname, port, username, group, tags, favorite,
  icon, color, notes), Authentication (identity selection, per-host overrides, agent toggle, agent
  forwarding opt-in with warning), Connection profile (timeouts, keepalive, terminal type/size,
  compression if supported), Advanced (jump host/forwarding in G7).
- Import actions: OpenSSH config import preview dialog showing hosts/identities to import; key
  import dialog with passphrase prompt and metadata preview.

### 2.2 Terminal Workspace

- Dockview tabs/splits with panel headers; terminal fills panel body with minimal padding (2–4 px).
- Terminal panel header shows host label, connection state dot, tab close, split/menu actions.
- Focused terminal captures keyboard; application shortcuts use documented patterns (see §5); a
  small overlay/hint appears when observer mode or non-owner input is active.
- Search overlay (`Ctrl/Cmd+F` within terminal), copy/paste via system shortcuts and context menu.
- Session state banners: connecting/auth prompts, host key prompt, disconnected/failed with error
  code and reconnect action, detached/reattached notice, output gap notice.
- Keyboard-interactive prompt dialog shows prompts and masked inputs; responses only sent to the
  pending auth attempt.
- Multiple workspaces switchable via workspace switcher in top bar/command palette.

### 2.3 Vault

- Locked state: unlock dialog/form with password, optional keychain unlock button, recovery link,
  auto-lock indicator. No secret content visible while locked.
- First run: create vault wizard (password + confirmation, strength guidance, recovery key display
  with save confirmation, optional keychain unlock, auto-lock setting).
- Vault management dialog/panel: change password, regenerate recovery key, rotate vault key
  (warning + backup suggestion), backup (passphrase prompt, save file via native dialog), restore
  (file picker + passphrase + confirmation).
- Security warning copy is concise and technical, not marketing.

### 2.4 SFTP and Transfers

- SFTP panel: dual-pane optional; path breadcrumb, list (name, size, mtime, permissions, type),
  refresh, upload/download actions, drag-and-drop from OS (Tauri file drop events), context menu
  (rename, delete with confirm, chmod, copy path).
- Transfer queue panel: progress, speed/bytes, cancel/retry, error details. Transfers continue in
  daemon when panel closed if session alive.
- Remote editor: Monaco (or chosen lightweight editor) panel with file path, modified indicator,
  save with conflict detection dialog showing overwrite/reload/diff options; never silent overwrite.

### 2.5 Sync

- Sync status panel/sidebar section: configured providers, last run/result, pending changes, conflict
  count, health/auth warnings.
- Provider setup wizard: choose provider, enter non-secret config, authenticate (OAuth opens system
  browser; device code display; PAT input masked and stored in vault), test connection, initial
  sync preview, device enrollment instructions.
- Conflicts view: list conflicts with local/remote summaries, open diff/compare, choose
  resolution, preserved conflict copies indicated.

### 2.6 Extensions and nxa

- Extensions manager: installed list, status, enable/disable/uninstall, install from local package
  (native file picker), permissions editor showing capability, scope, expiry, autonomous flag;
  revoke action.
- Approvals inbox/dialog: for extension/nxa sensitive requests; shows exact command/diff and target
  with Approve/Deny; timeout indicator.
- Extension panels render the constrained declarative UI inside the trusted shell; nxa assistant
  panel shows scoped host selection, task list, untrusted-content warning, and approvals link.
- Audit viewer: filterable list of security-sensitive actions (no secrets).

### 2.7 Settings

- Sections: General, Appearance (app/terminal themes, density, fonts), Terminal, Security (host key
  policy selection among ask/strict/accept-new, auto-lock, keychain, export toggle), Daemon,
  Web/Remote access (advanced, disabled by default), Sync, Shortcuts (editable keybindings with
  conflict detection), Extensions, About/Diagnostics (`messh doctor` output copy).
- Settings changes validate and show errors inline; security-relevant changes explain consequences.

## 3. Dialogs and Prompts

- Host key prompt: host, port, key algorithm, SHA-256 fingerprint in monospace, warning copy,
  buttons Cancel (default) / Trust (or Replace with extra confirmation). Shows previous fingerprint
  when changed; replacement requires explicit action and warns about MITM.
- Destructive confirm: target named explicitly (host/file/session), danger button not focused by
  default, Enter doesn't confirm destructive action unless explicitly tabbed/focused.
- Approval prompt: trusted shell UI; extension identity and reason clearly separated from
  extension-provided text; exact command in monospace; Deny default focus.
- Password/passphrase prompts: masked input, no autocomplete for vault password, optional "store in
  vault" checkbox where applicable (default off for server passwords unless chosen).
- Error dialog: plain-language message + stable error code + copy details (redacted); actions like
  Retry/Open logs/Doctor.

## 4. Native Integration

- Tauri commands exposed to the webview are minimal and allowlisted: get API bootstrap info,
  open external URL (validated scheme), native file dialogs (open/save) returning file content or
  path handled by narrow bridge, window controls if custom title bar is used, app info. No shell or
  unrestricted fs commands.
- Native file operations (backup save, key import/export, workspace/theme import, extension
  install; screenshots are out of scope) use system dialog conventions.
- Deep links/CLI args (for example open `messh://` not required in beta) are out of scope unless
  validated; avoid registering a URL scheme without security review.
- Updates: no silent auto-update in beta; releases documented with manual download/install unless a
  signed updater is later implemented and reviewed.

## 5. Keyboard Shortcuts (Defaults)

| Action | macOS | Windows/Linux |
| --- | --- | --- |
| Command palette | `Cmd+Shift+P` | `Ctrl+Shift+P` |
| Host search | `Cmd+K` | `Ctrl+K` |
| New terminal (host picker) | `Cmd+T` | `Ctrl+T` |
| Close panel | `Cmd+W` | `Ctrl+W` |
| Open workspace switcher | `Cmd+Shift+O` | `Ctrl+Shift+O` |
| Focus next/previous panel | `Cmd+Alt+Arrow` | `Ctrl+Alt+Arrow` |
| Toggle sidebar | `Cmd+B` | `Ctrl+B` |
| Split terminal right/down | `Cmd+D` / `Cmd+Shift+D` | `Ctrl+Shift+D` etc. |
| Lock vault | `Cmd+Shift+L` | `Ctrl+Shift+L` |
| Settings | `Cmd+,` | `Ctrl+,` |

Shortcuts are configurable with conflict detection; terminal-focused shortcuts that collide with
shell input must use an application modifier pattern documented in TUI/desktop docs. Users can
reassign/disable.

## 6. State and Error Presentation

- Loading: compact skeleton/spinner in content area, no blocking full-window overlay for background
  refreshes.
- Disconnected daemon: non-destructive banner "Daemon unavailable" with retry and diagnostics;
  cached non-sensitive UI state remains visible but actions disabled until reconnected.
- Vault locked: secret-dependent actions prompt unlock; session list still visible (metadata).
- Long operations (sync, key rotation, transfers) show background progress and continue in daemon;
  closing panel doesn't cancel unless explicit Cancel.
- No modal dialogs for non-critical notifications; use toasts/status bar. Approval and security
  prompts always require explicit user action.

## 7. Accessibility and Internationalization

Follows [accessibility.md](accessibility.md): full keyboard operation, focus management in dialogs,
ARIA labels, screen reader live regions for terminal/status updates, contrast targets, scaling,
reduced motion, localized strings and formatted dates.

## 8. Testing

- Frontend component tests for panels, dialogs, command palette, key prompts, approvals, conflict
  resolution, theme switching.
- Playwright e2e against a test daemon covering onboarding, vault setup/unlock, host add/connect
  (fixture SSH), workspace save/restore, SFTP transfer (mock/fixture), sync conflict UI, extension
  approval flow.
- Tauri smoke tests/manual checklist for native dialogs, file drop, window lifecycle, packaging
  (automated where platform allows).
