# Design System

## 1. Visual Identity

messh uses an original visual language called **Signal Grid**: a precise, high-density workspace
built around the terminal. It draws on native developer tools and terminal applications without
copying any product's assets or layouts.

Characteristics:

- Compact, information-dense layouts with clear hierarchy.
- Thin 1 px borders and flat surfaces; no decorative gradients, glassmorphism, or oversized
  rounded cards.
- A restrained cyan-blue "signal" accent used for focus, selection, and active state.
- Monospace typography for technical data (hostnames, paths, keys, terminal) and a system sans
  stack for UI chrome.
- Subtle, fast motion; motion is optional and honors reduced-motion settings.
- Light and dark themes are first-class, with independent terminal palettes.

## 2. Color Tokens

Tokens are exposed as CSS custom properties and mirrored in the theme JSON schema
(see [customization.md](customization.md)). Components use tokens, never raw hex values.

### 2.1 Dark Theme (`messh-dark`, default)

| Token | Value | Usage |
| --- | --- | --- |
| `--color-bg` | `#0D1117` | App background |
| `--color-surface` | `#12181F` | Panels, sidebar, cards |
| `--color-surface-elevated` | `#19212B` | Menus, dialogs, popovers |
| `--color-surface-hover` | `#1F2A36` | Hover rows/buttons |
| `--color-border` | `#26303B` | Dividers, panel borders |
| `--color-border-strong` | `#364352` | Active/focus borders |
| `--color-text` | `#E6EDF3` | Primary text |
| `--color-text-muted` | `#98A6B5` | Secondary text, metadata |
| `--color-text-subtle` | `#6E7D8D` | Placeholders, disabled |
| `--color-accent` | `#3FB6F5` | Primary actions, focus |
| `--color-accent-hover` | `#64C8FA` | Hover |
| `--color-accent-contrast` | `#04131F` | Text on accent |
| `--color-success` | `#3FB950` | Success |
| `--color-warning` | `#D29922` | Warning |
| `--color-danger` | `#F85149` | Error/destructive |
| `--color-info` | `#58A6FF` | Informational |
| `--color-focus-ring` | `#7FD1FF` | Keyboard focus outline |
| `--color-selection` | `#264F78` | Text selection |

### 2.2 Light Theme (`messh-light`)

| Token | Value |
| --- | --- |
| `--color-bg` | `#F3F5F8` |
| `--color-surface` | `#FFFFFF` |
| `--color-surface-elevated` | `#FFFFFF` |
| `--color-surface-hover` | `#EAF0F6` |
| `--color-border` | `#D0D7DE` |
| `--color-border-strong` | `#AFB8C1` |
| `--color-text` | `#1F2328` |
| `--color-text-muted` | `#57606A` |
| `--color-text-subtle` | `#6E7781` |
| `--color-accent` | `#0969DA` |
| `--color-accent-hover` | `#0550AE` |
| `--color-accent-contrast` | `#FFFFFF` |
| `--color-success` | `#1A7F37` |
| `--color-warning` | `#9A6700` |
| `--color-danger` | `#CF222E` |
| `--color-info` | `#0969DA` |
| `--color-focus-ring` | `#0969DA` |
| `--color-selection` | `#B6D7FF` |

### 2.3 Terminal Palettes (Built-in)

Dark terminal (`messh-terminal-dark`):

- Background `#0D1117`, foreground `#E6EDF3`, cursor `#3FB6F5`, selection `#264F78`.
- ANSI 0–7: `#0D1117`, `#F85149`, `#3FB950`, `#D29922`, `#58A6FF`, `#BC8CFF`, `#39C5CF`,
  `#B1BAC4`.
- ANSI 8–15: `#6E7D8D`, `#FF7B72`, `#56D364`, `#E3B341`, `#79C0FF`, `#D2A8FF`, `#56D4DD`,
  `#FFFFFF`.

Light terminal (`messh-terminal-light`):

- Background `#FFFFFF`, foreground `#1F2328`, cursor `#0969DA`, selection `#B6D7FF`.
- ANSI 0–7: `#24292F`, `#CF222E`, `#116329`, `#4D2D00`, `#0969DA`, `#8250DF`, `#1B7C83`,
  `#6E7781`.
- ANSI 8–15: `#57606A`, `#A40E26`, `#1A7F37`, `#633C01`, `#218BFF`, `#A475F9`, `#3192AA`,
  `#8C959F`.

Contrast requirements: primary text/background ≥ 4.5:1, large text/UI components ≥ 3:1, focus ring
≥ 3:1 against adjacent surfaces. Themes may be adjusted to maintain these; automated contrast
checks run in component/theme tests.

## 3. Typography

- UI sans stack: `system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans", "Helvetica Neue",
  Arial, sans-serif`.
- Monospace stack: `"JetBrains Mono", "SFMono-Regular", ui-monospace, Menlo, Consolas,
  "Liberation Mono", monospace` (bundled font optional; fallback must render well).
- Sizes: 11 px (metadata/status), 12 px (compact UI default), 13 px (comfortable/body), 14 px
  (headings/dialog titles), 20 px (onboarding headings); terminal font default 13 px configurable.
- Weights: 400 regular, 500 medium, 600 semibold (headings/active tabs).
- Line height: 1.4 UI; terminal line height configurable (default 1.2).
- Numeric/technical data uses tabular numerals where supported.

## 4. Spacing, Sizing, Radius

- Spacing scale (px): 2, 4, 8, 12, 16, 24, 32, 48. Base grid 4 px.
- Density modes: **compact** (default; row height 24–26 px, control height 28 px) and
  **comfortable** (row 30–32 px, control 32 px).
- Radius: 4 px controls/panels, 6 px dialogs/popovers; avoid pill shapes except status chips.
- Borders: 1 px `--color-border`; focused controls use focus ring plus `--color-border-strong`.
- Shadows: only elevated popovers/dialogs with subtle shadow in light theme; dark theme relies on
  border/elevation color.
- Icon size: 16 px default, 20 px for activity rail; Lucide icons with consistent stroke.

## 5. Core Components

| Component | Notes |
| --- | --- |
| Button | Variants: primary (accent), secondary (surface+border), ghost, danger; sizes sm/md; disabled/loading states; keyboard focus ring |
| IconButton | Square 28/32 px with tooltip and accessible label |
| Input / TextArea / Select | Label, helper/error text, invalid state, monospace option for paths/hosts |
| Checkbox / Radio / Switch | Accessible native semantics; clear focus |
| Dialog | Modal for confirmations/prompts; title, body, actions aligned right; Esc cancels unless destructive workflow requires explicit choice; focus trapped and restored |
| ConfirmDialog | Requires clear target/consequence text; destructive action uses danger style and is not default-focused |
| CommandPalette | Fuzzy command/action search with keyboard navigation; shows shortcuts; no network |
| Tabs | Compact tab strip with close buttons, middle-click optional; active indicator 2 px accent |
| Tree (hosts/groups) | Expand/collapse, keyboard arrows, multi-select optional, inline badges (tags/favorite), search filter |
| Table / List | Virtualized for large sets; row selection; context menu; sortable headers where applicable |
| Panel chrome | 28 px header with title, actions, overflow menu; drag handle; close/split controls |
| StatusBar | 24 px height; left: context/connection state; right: vault/sync/sessions/extensions; compact badges; tooltips |
| Toast / Notification | Bottom-right stack, auto-dismiss non-critical, persistent for errors/approvals; accessible live region |
| ApprovalPrompt | Trusted shell component; shows extension identity, capability, target, exact command/diff, Approve/Deny; cannot be rendered by extension content |
| Tooltip | Delayed (400 ms), keyboard accessible, never contains critical-only info |
| Empty state | Concise explanation and primary action; no marketing illustration panels |

## 6. Interaction States

- Hover: subtle surface change (fast, 80–120 ms).
- Active/pressed: slightly darker/lighter surface, no bounce.
- Focus: 2 px `--color-focus-ring` outline with 2 px offset; never removed without replacement.
- Selected: accent-tinted background/border consistent across lists/tabs/panels.
- Disabled: reduced contrast but still legible; tooltip explains if needed.
- Loading: compact inline spinner/skeleton only for content regions; avoid full-page spinners
  where layout is known.
- Errors: inline field errors plus toast/dialog for operation failures with stable error code shown
  in technical details.

## 7. Motion

- Durations: 80–120 ms micro-interactions, 160 ms panels/dialogs; easing ease-out.
- No decorative animation loops, parallax, or animated gradients.
- `prefers-reduced-motion` and the app setting disable non-essential transitions and animations.
- Terminal blink/animations follow terminal cursor/bell settings, not UI motion settings.

## 8. Iconography and Assets

- Lucide icon set only; custom icons must be original SVG assets added to the repository with
  license/provenance.
- No copied proprietary assets or trademarks from other SSH clients.
- App icon/logo is an original "messh" mark (to be designed during G5/G14); placeholder assets must
  be clearly marked and replaced before beta.

## 9. Internationalization Layout

- Components size to translated text; avoid fixed-width labels that clip in German-like expansions
  or CJK.
- Use `<html lang>` updates per locale; dates/times localized while APIs remain UTC.
- No text baked into images/icons; icons paired with labels or accessible names.
- Initial language English; string resources structured (no hardcoded strings in components).

## 10. Implementation Rules

- React components in `packages/ui` implement these tokens/components; app code composes them.
- Tailwind CSS configured to expose tokens as CSS variables and utility mappings; avoid arbitrary
  raw color classes outside the token system.
- shadcn/ui primitives may be used as accessible base components and restyled to match Signal Grid;
  avoid default shadcn visual identity (large rounded cards, purple accents).
- Visual regressions tested via component tests and representative Playwright screenshots where
  practical (no baseline images committed until visual testing is configured).
