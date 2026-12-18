# Accessibility

## 1. Targets

- Follow WCAG 2.2 AA for the web and desktop graphical interfaces where applicable.
- Keyboard-only operation for all user workflows (except inherently pointer actions like
  drag-and-drop, which must have keyboard alternatives).
- TUI accessibility is bounded by terminal emulators/screen readers; TUI must provide clear text
  output, keyboard navigation, and no reliance on color alone, and document limitations.

## 2. Contrast and Color

- Text contrast ≥ 4.5:1 for normal text and ≥ 3:1 for large text (≥18 px or 14 px bold).
- UI components, borders, focus rings ≥ 3:1 against adjacent colors.
- Status/selection/hover states must not rely on color alone; pair with icons, text, or shape.
- Built-in themes meet contrast checks; automated tests compute contrast ratios for token pairs
  and fail below thresholds. Custom themes below threshold show a warning and require confirmation.
- Terminal themes: foreground/background and ANSI color contrast checked for built-in palettes;
  user themes display warnings. Terminal content rendering must remain legible with minimum
  contrast option.

## 3. Keyboard Navigation

- Every interactive control is reachable via Tab/Shift+Tab or arrow keys according to standard
  patterns; no keyboard traps.
- Focus indicator always visible (2 px focus ring), including in terminal panel chrome, tabs,
  tree rows, dialogs, menus, drawers, and status bar buttons.
- Logical focus order matches visual order; dialogs/sheets trap focus while open and restore focus
  to the invoking control on close.
- Escape closes non-destructive overlays; destructive confirmation requires explicit action and
  does not accept accidental Enter on default Cancel/Deny.
- Shortcut reference available via command palette/help (`?`/`F1`), including TUI leader.
- Drag-and-drop docking, panel moving, tab reordering, and resizing have keyboard/menu alternatives
  (move panel to pane, split/close, resize presets via panel menu/command palette; TUI pane tree
  keys).
- Custom shortcuts configurable; conflicts surfaced clearly.

## 4. Semantics and Screen Readers

- Use semantic HTML elements/ARIA roles: navigation landmarks, main, complementary sidebar,
  dialogs (`role="dialog"` `aria-modal="true"` with accessible name/description), tabs
  (`tablist`/`tab`/`tabpanel`), trees (`tree`/`treeitem` with expanded/selected states), grids,
  menus, tooltips associated with triggers.
- Provide `aria-label`/`aria-labelledby` for icon buttons, status indicators, connection state,
  vault lock state, sync state, and counts.
- Live regions:
  - Politeness `assertive` for security prompts/errors requiring attention (host key, approvals,
    destructive failures) — use judiciously.
  - Politeness `polite` for status changes, transfer progress summaries (throttled), toast
    non-critical notices, connection state changes.
  - Avoid announcing every terminal output chunk; terminal accessibility mode provides
    user-initiated/controlled screen reader updates (see §5).
- Form fields have associated labels, descriptions, error text linked with `aria-describedby`,
  and invalid state `aria-invalid`.
- Tables/lists expose headers/roles; virtualized lists maintain accessible row semantics for the
  rendered window and support keyboard navigation.

## 5. Terminal Accessibility

- xterm.js supports screen reader mode (`screenReaderMode`); expose a toggle in terminal settings
  and terminal panel menu. When enabled, provide accessible DOM text buffer updates and navigation
  without flooding the screen reader; document performance tradeoffs.
- Terminal panel exposes accessible name including host/panel label and connection state.
- Output content is primarily visual terminal cells; screen reader mode is the supported path for
  reading terminal text. TUI support depends on the user's terminal emulator/screen reader; we
  ensure plain-text labels/status and avoid pure-color indicators.
- Copy/paste and search accessible via keyboard shortcuts and menu actions.
- Do not auto-announce terminal output via live regions by default.

## 6. Motion, Scaling, and Layout

- Honor `prefers-reduced-motion` and app setting: disable non-essential transitions/animations;
  loading indicators remain meaningful (static text/spinner allowed).
- Support browser zoom (web) and configurable font sizes (app UI + terminal independently) up to
  200% without loss of critical controls or horizontal page scrolling; layouts reflow and scroll
  within panels.
- Respect OS text scaling/high DPI; images/icons scale without blur where possible.
- Touch targets ≥ 40×40 px on small/mobile layouts; keyboard remains primary on desktop.
- No auto-playing media or flashing content; terminal bell visual mode is a gentle non-flashing
  indicator.

## 7. Internationalization and Input

- Externalize all UI strings (English initial; zh-Hans/zh-Hant/ja reserved). Layouts accommodate
  text expansion and CJK line breaking; no text embedded in images without accessible alternatives.
- Set document `lang` per locale; provide localized accessible names where applicable.
- RTL layout readiness: use logical CSS properties/flex order where feasible (no full RTL locale
  promised initially).
- Unicode/CJK terminal support: wide and combining characters, IME composition committed correctly
  in web/desktop terminals, paste/input not corrupting multi-byte sequences.
- Date/time/number formatting localized for display while API/storage remain UTC/canonical.

## 8. Error Identification and Help

- Errors are announced/displayed with plain-language message, target field/context, and stable
  error code in technical details; color is never the only indicator (icon + text).
- Destructive confirmations name the exact target and consequence in text.
- Security prompts (host key fingerprints, approvals) display full details as selectable text for
  screen readers and copying, with accessible descriptions of warning severity.
- Help/keybinding documentation accessible from command palette and settings.

## 9. Accessibility Testing

- Automated: axe-core (or equivalent) checks in component tests/Playwright for key screens at
  multiple viewports and themes; contrast token tests; keyboard-only Playwright flows for core
  workflows (host add/connect, vault unlock, workspace management, dialog navigation).
- Manual checklist per release: screen reader pass (VoiceOver on macOS, NVDA on Windows, Orca on
  Linux where available) for onboarding, host connection, host key prompt, approvals, settings;
  browser zoom 200%; reduced motion; keyboard-only session flow; CJK IME input.
- TUI: verify status bar hints, dialog navigation, terminal restore, and no color-only status.
- Record known accessibility gaps in [../roadmap/known-limitations.md](../roadmap/known-limitations.md)
  with mitigation plans rather than claiming full compliance without evidence.
