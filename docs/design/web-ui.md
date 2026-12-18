# Web UI Design

## 1. Relationship to Desktop

The web application is the same shared React/TypeScript frontend used by the Tauri desktop shell.
Visual design, panels, workspace, themes, shortcuts, and design tokens are identical; differences
are limited to browser constraints and launch/authentication.

## 2. Launch and Authentication Flow

1. User runs `messh web` (or desktop launches an endpoint).
2. Daemon starts/uses loopback web endpoint and opens `http://127.0.0.1:<port>/#bootstrap=<token>`
   in the browser.
3. Frontend reads the token from the location fragment, removes it from history, calls
   `POST /api/v1/auth/bootstrap`, and receives an HttpOnly SameSite=Strict session cookie.
4. If the token is expired/invalid, the page shows a clear message: run `messh web` again to get a
   fresh link. No password/master-password over unauthenticated channels.
5. Session expiry shows a reconnect prompt requiring a fresh bootstrap link from the daemon
   launcher; the UI does not embed a manual token entry by default (optional CLI-printed URL).
6. Logout button in settings/user menu clears the session.

The web page never displays the daemon token or stores long-lived tokens in `localStorage`.
Sensitive data is fetched via the authenticated API and held only in memory/React Query caches;
no secrets in browser persistent storage.

## 3. Browser Constraints and Feature Adaptation

| Feature | Web behavior |
| --- | --- |
| File upload/download | Browser File API and download streams via transfer content endpoints; no arbitrary server-side filesystem paths |
| Local file open/save | File picker inputs; save via browser download/File System Access API where available and permission granted |
| Remote SFTP transfers | Same transfer queue; drag-and-drop within browser pages supported |
| Desktop native dialogs | Not available; web uses HTML inputs |
| OS notifications | Optional browser Notification API only if user grants permission; in-app toasts always available |
| Clipboard | Browser clipboard APIs with user gesture; terminal copy/paste uses standard shortcuts and browser permissions; OSC 52 remains disabled by default |
| Local terminal | Local terminal panels are desktop/CLI/TUI features; web shows unavailable placeholder if a workspace requests one |
| Extension native interaction | Extensions run in daemon; web renders declarative panels and approvals like desktop |
| Open external links | Normal browser navigation with `noopener noreferrer`; terminal hyperlinks require explicit action |
| System tray/window controls | Not available |
| Keyboard | Browser/OS shortcut interception varies; application shortcuts are configurable and shown with platform-appropriate labels; terminal input takes precedence when focused |

## 4. Layout and Navigation

- Same application shell without native title bar: a compact app header contains workspace switcher,
  host search trigger, connection status, and status bar remains at the bottom.
- Sidebar/activity rail and Dockview workspace are shared with desktop; responsive layout rules
  apply (see [responsive-layout.md](responsive-layout.md)).
- On smaller screens the sidebar collapses into a drawer; docking may be simplified (tabs instead
  of multi-split in very small viewports) while saved desktop layouts remain untouched until the
  user explicitly saves from the small viewport.
- Browser history integration is minimal: no URL routing for terminal/session content by default
  (avoids leaking identifiers in history/referrers); workspace/panel selection stays in app state.

## 5. Web-Specific Screens and States

- **Connection/daemon lost:** full-width non-destructive banner with Retry and instructions to
  check `messh daemon status`; in-progress input is not auto-replayed; sessions may still be alive
  and are re-listed/reattached with buffer gap notices.
- **Multi-tab browser behavior:** each browser tab creates its own frontend session/attachments.
  Sessions are daemon-owned; input ownership prevents interleaving; a second tab attaching shows
  observer/ownership state and can request takeover. No shared browser local state for sessions.
- **Vault locked:** unlock prompt works over the authenticated session; master password submitted
  only to loopback API over HTTP (loopback) and never stored. For remote web access, TLS is
  mandatory.
- **Security banner:** remote access mode (if enabled by administrator) displays a persistent
  warning that browser access may expose terminal data to anyone with access to the session/device.
- **Download/upload safety:** uploaded files are treated as untrusted data (key/config parsers
  validate and bound sizes); downloaded files are user-initiated only.

## 6. Browser Support

- Target current stable Chrome/Chromium, Firefox, Safari, and Edge on desktop platforms.
- WebView2/WKWebView/WebKitGTK in Tauri are supported equivalents for the desktop shell.
- Graceful degradation: if a browser API is missing (for example File System Access), fall back to
  standard file input/download.
- No IE/legacy browser support. Mobile browsers render responsive read/basic-operations layouts;
  full terminal usability on mobile is not guaranteed or claimed for beta.

## 7. Security UI Requirements

- Never render remote/terminal text as HTML; xterm.js/canvas used for terminal.
- CSP strictly enforced by the server; no inline scripts, no eval, no third-party CDNs/fonts by
  default (fonts served locally). External link opening validated.
- Session cookie not accessible to JS; CSRF custom header and Origin checks applied by the API
  client automatically.
- The frontend displays security-relevant prompts (host key, approvals, destructive confirms)
  identically to desktop with clear target information; browser-originated approvals are explicit
  user actions and cannot be triggered by remote content or extension UI.
- Error details shown to users avoid secrets; "copy diagnostics" includes redacted info only.

## 8. Internationalization and Accessibility

- Same i18n string catalog and RTL-ready layout structure (initial languages: English; zh-Hans,
  zh-Hant, ja reserved).
- Keyboard-only operation, focus management, ARIA live regions, contrast and reduced motion follow
  [accessibility.md](accessibility.md).
- Responsive layout follows [responsive-layout.md](responsive-layout.md).

## 9. Testing

- Playwright e2e against a local test daemon: bootstrap auth, session expiry/reconnect, host/session
  workflows, workspace restore, responsive breakpoints, CSP header verification, cross-origin/CSRF
  behavior at browser level where feasible.
- Component tests for browser-adapted panels (file pickers, download/upload states, unavailable
  panels).
- Manual checklist for Safari/Firefox/Chrome clipboard and download behavior.
