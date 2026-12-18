# Customization

## 1. Scope

Users can customize application/terminal themes, fonts, density, sidebar/status bar visibility,
keyboard shortcuts, workspace layouts, and snippets. Customization is data-driven, validated, and
never executes code.

## 2. Theme Format (`messh-theme`, version 1)

Theme files are JSON, imported/exported via UI/CLI and stored as `themes` entities or built-ins.

```json
{
  "format": "messh-theme",
  "version": 1,
  "id": "com.example.solar-signal",
  "name": "Solar Signal",
  "kind": "application",
  "colors": {
    "bg": "#0D1117",
    "surface": "#12181F",
    "surface_elevated": "#19212B",
    "surface_hover": "#1F2A36",
    "border": "#26303B",
    "border_strong": "#364352",
    "text": "#E6EDF3",
    "text_muted": "#98A6B5",
    "text_subtle": "#6E7D8D",
    "accent": "#3FB6F5",
    "accent_hover": "#64C8FA",
    "accent_contrast": "#04131F",
    "success": "#3FB950",
    "warning": "#D29922",
    "danger": "#F85149",
    "info": "#58A6FF",
    "focus_ring": "#7FD1FF",
    "selection": "#264F78"
  },
  "typography": {
    "font_family": "",
    "font_size": 12,
    "mono_font_family": "",
    "mono_font_size": 13,
    "line_height": 1.2
  }
}
```

Terminal theme (`"kind": "terminal"`):

```json
{
  "format": "messh-theme",
  "version": 1,
  "id": "com.example.terminal-dusk",
  "name": "Terminal Dusk",
  "kind": "terminal",
  "terminal": {
    "background": "#0D1117",
    "foreground": "#E6EDF3",
    "cursor": "#3FB6F5",
    "cursor_accent": "#0D1117",
    "selection_background": "#264F78",
    "selection_foreground": "#E6EDF3",
    "ansi": [
      "#0D1117", "#F85149", "#3FB950", "#D29922",
      "#58A6FF", "#BC8CFF", "#39C5CF", "#B1BAC4",
      "#6E7D8D", "#FF7B72", "#56D364", "#E3B341",
      "#79C0FF", "#D2A8FF", "#56D4DD", "#FFFFFF"
    ],
    "bold_is_bright": false,
    "minimum_contrast": 4.5
  }
}
```

Validation rules:

- `format` literal and `version` supported; unknown major rejected.
- `kind` determines required fields: `colors` for application; `terminal` for terminal.
- Colors must be valid hex (`#RGB`, `#RRGGBB`) within gamut; `ansi` exactly 16 entries for terminal.
- Numeric ranges: font sizes 8–32, line height 1.0–2.0, contrast 1–21.
- IDs unique; built-in themes can be duplicated but not modified/deleted; imported themes get
  validated IDs and can be renamed.
- No JavaScript, CSS injection, HTML, URLs loaded, or external font fetches in theme data. Fonts
  reference family names only; font files are installed by the user/OS or bundled separately.
- File size limit 256 KiB. Validation is strict: unknown fields are rejected in v1 rather than
  silently preserved, so future additive fields require a version increment or an explicitly
  documented forward-compatible mechanism.
- Contrast warning: themes failing minimum contrast ratios show a warning badge and require
  explicit confirmation on activation (accessibility preference); built-ins meet targets.

## 3. Application vs. Terminal Themes

- Selected independently (`appearance.theme`, `terminal.theme`).
- Built-ins: `messh-dark`, `messh-light` (application); `messh-terminal-dark`,
  `messh-terminal-light` (terminal).
- Changing themes applies live; terminal panes update palette without altering PTY terminal type
  or restarting sessions.
- Follow-system option may select light/dark variants based on OS/browser preference (opt-in
  setting; user selection overrides).

## 4. Fonts and Density

- UI font family/size, monospace family/size, terminal font family/size/weight/line height/letter
  spacing are configurable (values stored in settings/theme).
- Missing font families fall back to the design system stacks; UI never blocks on font availability.
- Density: `compact` (default) and `comfortable` control spacing/row heights across components.
- Sidebar placement (left/right), width, visibility; status bar visibility and item selection
  (`vault`, `sync`, `sessions`, `extensions`, `connection`) configurable.
- Focus mode (hide chrome), fullscreen terminal mode per panel via commands.

## 5. Keyboard Shortcuts

- Keybinding schema: action id → chord string, platform-specific overrides allowed, context
  (`global`, `terminal`, `tui`) where applicable.
- Example:

```json
{
  "format": "messh-keybindings",
  "version": 1,
  "bindings": {
    "command_palette": "Mod+Shift+P",
    "host_search": "Mod+K",
    "new_terminal": "Mod+T",
    "close_panel": "Mod+W",
    "toggle_sidebar": "Mod+B",
    "lock_vault": "Mod+Shift+L",
    "tui.leader": "Ctrl+Space",
    "tui.new_tab": "t"
  }
}
```

- `Mod` maps to Cmd on macOS and Ctrl elsewhere; explicit `Ctrl`/`Alt`/`Shift` chords supported.
- Validation: unknown actions rejected (or warned), duplicate bindings in same context flagged with
  conflict resolution UI, unsupported key names rejected.
- Terminal-focused application shortcuts use documented patterns and remain configurable; TUI
  leader is configurable and double-leader sends literal key.
- Reset to defaults and import/export supported.

## 6. Workspaces and Presets

- Workspaces conform to [../specifications/workspace-format.md](../specifications/workspace-format.md).
- Users can save multiple workspaces, import/export JSON, set active, and choose whether a terminal
  panel auto-connects on restore (default off).
- Workspace presets are validated static JSON; no code.

## 7. Snippets

- Parameterized snippets (`{{name}}`) with groups/tags/favorites, host-specific/global scope.
- Insert vs. execute are distinct actions; preview required; destructive or imported/synced
  snippets require confirmation; never auto-executed.
- Snippet packs from declarative extensions/import files are stored inert.

## 8. Extensibility Boundaries

- Extensions may contribute themes, snippets, keybinding presets, workspace presets, commands,
  panels, and status items through the validated manifest/API.
- No arbitrary CSS/JS from themes or workspace data; extension runtime UI uses the constrained
  component protocol (see [../specifications/extension-api.md](../specifications/extension-api.md)).
- Community themes are reserved as a future curated/importable feature; validation remains mandatory.

## 9. Import/Export UX

- Import: file picker/CLI path reads bounded content, validates schema, shows preview (name, kind,
  validation warnings/errors), requires confirmation before saving/activating.
- Export: writes validated JSON to a user-selected path (0600 recommendation) or copies to
  clipboard where appropriate; no secrets included.
- Import failures report precise errors (field/path) without applying partial invalid data.

## 10. Testing

- Schema validation tests: valid/invalid colors, ANSI length, sizes, unknown formats/versions,
  oversized files, missing fields, no JS/CSS accepted.
- Contrast analysis tests for built-in themes and warnings for imported themes.
- Keybinding parsing/conflict tests including Mod mapping across platforms.
- Theme switching in UI/TUI tests; terminal palette mapping tests (true color/256 fallback).
- Import/export round trips and workspace/theme/snippet inertness (no execution/auto-connect).
