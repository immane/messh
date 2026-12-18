# 0008 — Shared React Frontend, xterm.js, Dockview, Tauri 2 Desktop

- **Status:** Accepted

## Context

Web and desktop must share one frontend (requirement FR-IFACE-05), render interactive terminals,
support customizable docking workspaces, be accessible/keyboard-friendly, and constrain native
access from the desktop shell. The TUI is separate and implemented in Rust.

## Decision

- Build one React + TypeScript + Vite frontend with Tailwind CSS design tokens and accessible
  component primitives (shadcn/ui primitives customized to the Signal Grid design system, all
  tokens defined locally). State: TanStack Query for server state/event invalidation, Zustand for
  local UI/workspace state; i18n string catalog; strict TypeScript.
- Terminal rendering via `@xterm/xterm` with fit/search and restricted web-links/clipboard addons;
  binary terminal stream frames feed xterm outside React rerender paths with credit flow control.
- Workspace docking uses Dockview at runtime, but persistence/export uses messh's own versioned
  workspace tree (ADR/format in `docs/specifications/workspace-format.md`); Dockview internals are
  never persisted.
- Desktop packaging uses Tauri 2 with system WebView and minimal allowlisted commands/capabilities
  (open validated external URL, native file dialogs via narrow bridge, app info/window lifecycle);
  no unrestricted shell/fs command. Web security (cookie bootstrap, CSRF, Origin/Host, CSP) is
  enforced by the loopback server regardless of desktop shell.
- Shared frontend consumes the same API/event protocols as TUI/CLI; browser-specific limitations
  (local terminal, file system access) degrade with placeholders/standard file APIs.

## Consequences

- One UI codebase for web and desktop; consistent design/accessibility, smaller maintenance load.
- WebView differences (WKWebView/WebView2/WebKitGTK) and xterm.js/Dockview upgrade risk require
  cross-platform testing and the versioned workspace abstraction.
- Tauri capability minimization and CSP must be reviewed on every change; devtools disabled in
  release builds by default.
- Alternative considered: native UI toolkit (rejected: duplicate web/desktop frontends, slower
  iteration, less consistent); Electron (rejected: larger bundle/resource use and weaker native
  security posture); persisting Dockview serialization directly (rejected: upgrade fragility).
