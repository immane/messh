# Responsive Layout

## 1. Breakpoints

| Class | Width | Primary use |
| --- | --- | --- |
| Small | `< 768px` | Phone/narrow browser; read/basic operations |
| Medium | `768–959px` | Small tablet/window; collapsible sidebar |
| Compact desktop | `960–1279px` | Default laptop window; full docking with collapsed sidebar option |
| Wide | `≥ 1280px` | Full workspace; sidebar + docking comfortable |

Breakpoints apply to web and desktop (window resizing); TUI uses terminal columns/rows instead
(see [tui.md](tui.md)).

## 2. Layout Behavior

### Wide (≥1280 px)

- Activity rail (40 px) + expanded sidebar (default 280 px, resizable 220–360) + workspace.
- Full Dockview splits, tabs, drag/drop, panel headers.
- Status bar shows full labels and indicators.

### Compact desktop (960–1279 px)

- Sidebar defaults collapsed to rail or overlay drawer if the user had it open; workspace gains
  width. User can pin sidebar open; layout ratios clamp to minimum pane sizes.
- Nested splits render with minimum sizes (for example terminal min 320×200 px); panels below
  minimum show overflow/scroll or collapse suggestion rather than unusable 0-size panes.
- Status bar collapses text labels to icons with tooltips/accessible names.

### Medium (768–959 px)

- Sidebar is an overlay drawer; workspace full width.
- Docking supports tabs and at most one split direction by default; complex saved layouts still
  open but panels stack/maximize with a panel switcher if space insufficient.
- Dialogs become full-height sheets/drawers where appropriate while preserving focus trapping.

### Small (<768 px)

- Single-pane layout by default: panel switcher/tabs; host list full screen; terminal pane full
  width with fit; auxiliary panels opened as sheets.
- Touch targets ≥ 40×40 px; hover-only affordances have tap equivalents/context menus.
- Terminal experience is limited on mobile browsers: keyboard accessory bar is not required for
  beta, but terminal should remain usable with virtual keyboards and fit/resize; document
  limitations.
- No horizontal page scrolling; wide tables scroll within their container.

## 3. Docking and Panel Minimums

- Terminal panels: minimum 320 px width × 200 px height (or 40 columns × 10 rows in TUI); fit
  addon recomputes xterm dimensions on resize.
- Auxiliary panels: minimum 240 px width; if smaller, show compact placeholder/maximize action.
- Split sizes are normalized proportions; on smaller viewports ratios clamp to minimums but the
  saved workspace JSON is not overwritten automatically. Only an explicit "Save workspace" from the
  current viewport persists the new arrangement (UI warns if saving a modified responsive layout
  would overwrite a desktop layout; offer Save As).
- Hidden/collapsed panels remain in workspace state and can be restored from panel menu/command
  palette.

## 4. Interaction and Accessibility

- Keyboard focus order follows visual order; overlay drawers/sheets trap focus and restore on
  close.
- All controls reachable via keyboard at every breakpoint; drag/drop docking has keyboard
  alternatives (move panel to pane/split commands in panel menu and command palette).
- Font sizes and zoom: browser zoom and app font settings work at all breakpoints without clipping
  critical controls; terminal font remains configurable independently.
- Orientation changes trigger refit/resize broadcasts to the active session when input owner;
  non-owner clients show resized dimensions from events.

## 5. Responsive State Persistence

- Responsive collapse (sidebar hidden by viewport, panels stacked) is ephemeral UI state and not
  saved into workspace files automatically.
- User preferences like sidebar width/placement are saved in settings and clamped on load to valid
  ranges for the current viewport.
- Workspace import on small screens shows layout intact when window grows; placeholder/panel
  switcher behavior ensures no panel is lost.

## 6. Testing

- Playwright viewport tests at 375×812, 768×1024, 1024×768, 1440×900 for key screens: host
  browser, terminal workspace, dialogs, command palette, settings, sync conflicts.
- Verify no page-level horizontal overflow, focus trap works in drawers, terminal fit updates on
  resize, keyboard-only navigation at each breakpoint.
- Snapshot tests for responsive panels where practical; manual check for OS virtual keyboard
  behavior on mobile browser (documented limitations).
