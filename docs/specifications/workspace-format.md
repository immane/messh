# Workspace Format Specification (v1)

## 1. Goals

- Persist customizable dock layouts independently of live SSH sessions.
- Use a stable versioned tree model that does not depend on Dockview's internal serialization
  format, so UI library upgrades do not corrupt saved workspaces.
- Handle missing panel types, extensions, and remote sessions gracefully.
- Validate imported workspaces strictly (no executable content).

## 2. File Envelope

Workspace import/export file (`*.messh-workspace.json`) and API representation:

```json
{
  "format": "messh-workspace",
  "version": 1,
  "id": "0190c9c4-4b5e-7c3a-9f1e-6a2b3c4d5e6f",
  "name": "Default",
  "created_at": "2026-01-01T00:00:00.000Z",
  "updated_at": "2026-01-01T00:00:00.000Z",
  "active_panel_id": "terminal-1",
  "focus_mode": false,
  "layout": {
    "type": "split",
    "direction": "horizontal",
    "sizes": [0.24, 0.76],
    "children": [
      { "type": "panel", "panel_id": "hosts-1" },
      {
        "type": "split",
        "direction": "vertical",
        "sizes": [0.7, 0.3],
        "children": [
          { "type": "tabs", "panel_ids": ["terminal-1", "terminal-2"], "active_panel_id": "terminal-1" },
          { "type": "panel", "panel_id": "sftp-1" }
        ]
      }
    ]
  },
  "panels": [
    {
      "id": "hosts-1",
      "type": "host_browser",
      "title": "Hosts",
      "params": {},
      "state": {},
      "unavailable": false
    },
    {
      "id": "terminal-1",
      "type": "terminal",
      "title": "prod-web-1",
      "params": { "host_id": "0190c9c4-4b5e-7c3a-9f1e-6a2b3c4d5e6f", "identity_id": null, "terminal_type": "xterm-256color" },
      "state": { "cols": 120, "rows": 32 },
      "unavailable": false
    }
  ],
  "status_bar": { "visible": true, "items": ["vault", "sync", "sessions", "extensions"] },
  "sidebar": { "visible": true, "width_px": 280, "placement": "left" }
}
```

Limits: file ≤ 1 MiB, panels ≤ 128, depth ≤ 32, string lengths bounded, numeric ranges validated.

## 3. Layout Tree

Node types:

- `panel`: `{ "type": "panel", "panel_id": "<id>" }` renders a single panel.
- `tabs`: `{ "type": "tabs", "panel_ids": ["..."], "active_panel_id": "<id?>" }` renders tabbed
  panels; `panel_ids` is non-empty with unique ids; `active_panel_id` is optional and when present
  must be one of `panel_ids` (default: first id). Tabs nodes have no sizes; tab widths are a UI
  concern.
- `split`: `{ "type": "split", "direction": "horizontal"|"vertical", "sizes": [f64...],
  "children": [node...] }`; at least two children; `sizes` length matches children and sums to
  approximately 1.0 (normalized on load); each child ratio > 0 (minimum clamp applied in UI).

Rules:

- Every `panel_id` referenced by the layout exists in `panels`; duplicates in the same tabs node
  are invalid; the same `panel_id` must not appear twice in the tree.
- Empty layout is invalid for a workspace; fallback default layout is created if a saved layout is
  unrecoverable, preserving the original as a backup alongside.
- Mapping to Dockview: the frontend converts the tree to/from Dockview layout state at runtime; only
  the tree model and panel metadata are persisted/exported. Dockview-specific fields are never
  stored in `state` (which is app-defined panel state) to keep format independent.

## 4. Panel Types and Parameters

| Type | Purpose | `params` examples | Notes |
| --- | --- | --- | --- |
| `terminal` | SSH or local terminal | `{ "host_id", "identity_id?", "terminal_type?", "local": false }` | Live session binding is ephemeral; on restore, creates a new connection prompt/action and never auto-connects by default (see §6) |
| `host_browser` | Host tree/search | `{ "group_id?" }` | |
| `sftp_browser` | Remote file browser | `{ "session_id?" }` or `{ "host_id?" }` | Session ids are ephemeral; unresolved state prompts |
| `file_editor` | Remote/local text editor | `{ "host_id?", "path?" }` | Remote editing uses SFTP conflict detection |
| `transfer_queue` | Transfers | `{}` | |
| `snippet_manager` | Snippets | `{ "group_id?" }` | |
| `connection_info` | Selected session/host info | `{ "session_id?" }` | |
| `session_manager` | All sessions | `{}` | |
| `server_monitoring` | Host metrics (future/extension) | `{ "host_id?" }` | Placeholder if unsupported |
| `logs` | Application logs | `{ "filter?" }` | Never secrets |
| `sync_status` | Sync status/conflicts | `{}` | |
| `extension_panel` | Extension-contributed panel | `{ "extension_id", "extension_panel_id" }` | Validated; unavailable if extension inactive/missing. `extension_panel_id` refers to the panel declared in the extension manifest |
| `nxa_assistant` | nxa panel (extension) | `{ "host_id?", "session_id?" }` | Hidden/unavailable if nxa extension not installed/enabled |

Unknown panel types from a newer version or missing extension are accepted on import with
`unavailable: true` and rendered as a placeholder with a close/remove action. Unknown fields in
panel params/state are preserved when resaving if the panel type is unknown (bounded size) so
round-tripping with newer versions does not silently drop data.

## 5. Panel State Rules

- `state` contains panel-specific UI state only (dimensions, filters, editor view, split internal
  state), never secrets, credentials, terminal output, or auth tokens.
- Terminal panel state may store dimensions/theme preferences and host reference; it MUST NOT store
  terminal buffer contents or session ids as required state.
- `params.host_id` references a host record; if the host was deleted, panel shows a missing-host
  state and allows choosing another host; it never silently connects elsewhere.
- Remote file paths are plain strings displayed as data; no automatic file open/execute on restore.

## 6. Restoration Semantics

- Workspaces persist layout/panel definitions only. Live SSH sessions and daemon session ids are
  not persisted as restorable state.
- On application/daemon restart, restored terminal panels show a disconnected placeholder with the
  referenced host (if still available), a "Connect" action, and no automatic connection unless the
  user explicitly enables an opt-in auto-connect setting (default off; documented security/privacy
  tradeoff).
- Restoring on another device via sync may reference host ids not yet synced/available or
  extension panels not installed: show unavailable placeholders and preserve the layout.
- Active workspace is stored locally (`workspaces.is_active`); syncing workspaces does not force
  layout changes on another device silently — the user selects/restores them.
- Missing/corrupt layout fallback: create default workspace layout, keep a backup of the malformed
  JSON in logs/data (without secrets) and report a non-fatal notification.

## 7. Workspace Management

API endpoints in [api.md](api.md): list/create/get/update/delete/activate. CLI/TUI/UI operations:
save current layout, rename, duplicate, delete, export, import, set active.

- Multiple saved workspaces supported; each has unique id and name (names not necessarily unique,
  UI disambiguates).
- Create default workspace on first run (host browser + terminal placeholder + status bar).
- Import validates schema/version/limits; rejects executable/unknown critical content; unknown
  panel types allowed as unavailable placeholders; import cannot trigger active-session actions.
- Export excludes local/ephemeral session ids and any sensitive state; format identical for sync and
  file export.

## 8. Responsive and Customization Integration

- Sidebar visibility/placement/width, status bar visibility/items, focus mode, and panel visibility
  are part of workspace or app settings as documented; layout ratios clamp to minimums on small
  screens, and responsive behavior may collapse sidebars without overwriting the saved desktop
  layout until the user explicitly saves.
- Theme selection is application-level/settings-level; workspaces may optionally store a preferred
  theme id as non-critical metadata (validated existence; fallback to current/default if missing).

## 9. Validation Summary

Required checks on load/import/save:

1. `format` literal, `version` supported integer (unknown major rejected with clear error).
2. IDs are valid UUID/string identifiers within length bounds; references consistent.
3. Layout tree structure valid, acyclic, every panel referenced exists, no duplicate placements,
   sizes finite positive normalized.
4. Panel types known or marked unavailable; extension references validated against installed
   IDs when available; params/state size bounded.
5. No secrets/tokens/terminal contents allowed in state. Enforcement is by construction: schema
   restricts `state` to validated, type-specific fields per panel type, rejects secret-looking keys
   (`password`, `passphrase`, `private_key`, `token`, `secret`, `auth`), and bounds total size.
   This validation is defense-in-depth, not a guarantee against user-entered sensitive notes.

## 10. Test Scenarios

- Round-trip create/save/load/export/import for complex nested splits/tabs.
- Missing host, deleted host, missing extension panel, unknown panel type, corrupt JSON, oversized
  file/tree, duplicate panel references, invalid sizes.
- Restore after daemon restart: placeholders shown, no auto-connect, no session-id dependence.
- Dockview layout conversion equivalence in frontend tests for representative layouts.
- Sync import from another device with unresolved references preserves layout and shows
  placeholders.
