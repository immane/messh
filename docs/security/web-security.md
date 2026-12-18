# Web Security

## 1. Scope and Boundary

The browser frontend (`messh web`) and the Tauri WebView use the same shared web application and
talk to the daemon's loopback HTTP/WebSocket endpoint. Desktop also uses Tauri native capabilities
through a narrow allowlist.

Security boundary statement (must be documented to users):

> A compromised browser, browser extension, or frontend page with an authorized session can access
> terminal data and perform operations permitted to that session while it remains valid. messh
> protects against other local users, cross-origin web attackers, and unauthenticated network
> access; it does not protect against malware running in the user's browser or OS account.

## 2. Default Network Posture

- Web endpoint binds to loopback only (`127.0.0.1` and/or `::1`), default port ephemeral or
  configured loopback port.
- Remote access is disabled by default. It requires explicit `[web] remote_access = true`, explicit
  bind address, application authentication configuration, and TLS termination (reverse proxy or
  TLS listener). Tailscale/private network is not a substitute for application authorization.
- No public TCP listener is started for normal CLI/TUI/desktop use.

## 3. Bootstrap and Sessions

1. Server generates random 256-bit single-use bootstrap token, TTL default 60 seconds, bound to
   loopback origin.
2. Launcher opens `http://127.0.0.1:<port>/#bootstrap=<token>`; token is in the URL fragment (not
   sent to the server in navigation requests or referrers).
3. Frontend clears the fragment from the URL and calls `POST /api/v1/auth/bootstrap`.
4. Server validates token, marks used, creates an opaque session (server-side random id stored
   hashed, idle timeout default 30 min, absolute lifetime default 12 h), and sets cookie:
   `HttpOnly; SameSite=Strict; Path=/; Secure` (when HTTPS).
5. Logout destroys server session and clears cookie. Daemon restart invalidates sessions.
6. Bootstrap failures are rate-limited; reused/expired tokens return `auth_bootstrap_invalid`.

## 4. CSRF, Origin, and Host Validation

- State-changing requests require:
  - valid session cookie or bearer token;
  - `Origin` header matching the exact allowed origin (`http://127.0.0.1:<port>`,
    `http://[::1]:<port>`, `http://localhost:<port>` as configured);
  - custom header `X-Messh-Requested-With: messh` (browsers must preflight cross-origin requests;
    server never returns permissive CORS headers).
- `SameSite=Strict` on session cookie.
- WebSocket upgrades validate `Origin` and authenticate via cookie/bearer; cross-origin upgrades
  rejected before upgrade. Subprotocol/attachment checks prevent attaching to another session
  without authorization.
- `Host` header must be an allowed loopback host (with port) or explicitly configured host for
  remote access. This prevents DNS rebinding where a malicious domain resolves to 127.0.0.1.
- Preflight `OPTIONS` requests are answered only for allowed origins; unknown origins receive no
  permissive allow headers.
- `Referrer-Policy: no-referrer` (or same-origin) on responses.

## 5. Content Security Policy and Headers

Production responses include:

```text
Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self' ws://127.0.0.1:<port> ws://[::1]:<port>; frame-ancestors 'none'; base-uri 'none'; form-action 'self'; object-src 'none'
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: no-referrer
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
```

- No `unsafe-inline`/`unsafe-eval` in script-src. Vite production build avoids inline scripts or
  uses hashes/nonces integrated into the server headers.
- `connect-src` limited to the exact loopback origin(s). No arbitrary external connections from the
  frontend; provider OAuth flows open via system browser or approved navigation, not fetch.
- Development mode may relax only for the Vite dev server on loopback with explicit dev config; not
  used in packaged builds.
- HSTS only when served over HTTPS (remote mode).
- Static assets served from the binary/disk with correct MIME types and no directory traversal.

## 6. XSS and Content Handling

- React renders untrusted strings as text; never use `dangerouslySetInnerHTML` for remote/terminal
  content, host names, logs, errors, or extension messages.
- Terminal content is rendered by xterm.js canvas/controlled DOM, not HTML injection. Hyperlink
  opening requires explicit user action and scheme allowlist (`https`, `http`; no `javascript:` or
  `file:`).
- Terminal titles, host names, file names, extension panel labels, and error messages are sanitized
  (strip control chars, length limits).
- Markdown/rich text preview (if added) must use a safe renderer with HTML disabled or sanitized
  and CSP-restricted.
- Workspace/theme/extension inputs are schema-validated; no `eval`, `new Function`, or dynamic
  script loading from imported data.
- Frontend dependencies audited; lockfile pinned.

## 7. WebSocket Security

- Event and terminal WebSockets require an authenticated session or bearer token and Origin check.
- Per-connection authorization: attachments reference session ids the client is authorized to
  access; no implicit wildcard.
- Message size limits (terminal input frame ≤ 64 KiB default, control JSON ≤ 256 KiB), rate limits
  for input bursts, bounded per-connection queues, disconnect on slow consumption.
- No sensitive data in URLs/query parameters (tokens only in fragment bootstrap and cleared
  immediately; session cookie/bearer used for WS). Attachment ids are not auth tokens by themselves.
- Binary terminal frames validated (kind, length, dimensions) and malformed frames close the
  connection with a protocol error.
- Cross-site WebSocket hijacking is blocked by Origin validation plus cookie/bearer auth.

## 8. Tauri Desktop Hardening

- Minimal Tauri capabilities: no shell plugin, no unrestricted filesystem plugin, no arbitrary HTTP
  proxy command. Native dialogs exposed through scoped commands only.
- The webview receives the loopback endpoint and bootstrap material only; all destructive operations
  still require API-level authorization and confirmation.
- Configure navigation allowlist and disable remote URL loading; external links open via validated
  system opener command with scheme restrictions.
- Tauri IPC commands validate arguments, avoid path traversal, and never accept arbitrary commands.
- CSP configured for the desktop webview with the same strictness as browser production.
- Packaged app does not enable devtools in release builds by default.

## 9. Remote Web Access (Opt-In)

When enabled:

- TLS is mandatory (reverse proxy or built-in TLS config); reject plaintext bind to non-loopback.
- Application authentication is mandatory: at minimum an access token hash configured in
  `config.toml` (generated by CLI, never logged) or an authenticated reverse proxy providing
  identity headers from a trusted proxy address list. No "trust the network" mode.
- Cookies must be `Secure`; Origin/Host validation configured for the public hostname; CSRF
  protections remain.
- Restrict default permissions: remote sessions are still the owner's data; document that anyone
  with authorized access has full owner operations including terminal access.
- Rate limits and lockout on auth failures; request size limits; logs avoid tokens/passwords.
- Document that self-signed certificates require explicit user trust and that TLS verification must
  remain enabled in clients.
- Remote access is an advanced feature; UI shows a persistent warning while enabled.

## 10. Launcher Behavior

- `messh web` prints the loopback URL without the bootstrap token (token placed in fragment opened
  in browser or copyable bootstrap URL with warning).
- Browser opening uses the OS default browser with the loopback URL; no query-string tokens.
- Port conflicts fail clearly; never fall back to binding 0.0.0.0.
- Web server stops when daemon stops; runtime token files are removed.

## 11. Security Tests

- Bootstrap token single-use, expiry, reuse rejection, wrong origin rejection.
- Cookie flags (HttpOnly/Secure when HTTPS/SameSite=Strict) in responses.
- CSRF: cross-origin POST without custom header/origin rejected; allowed origin accepted; OPTIONS
  handling restricted.
- DNS rebinding: requests with non-loopback Host header rejected.
- WebSocket: cross-origin upgrade rejected; missing auth rejected; oversized/malformed frames closed.
- CSP headers verified in production build; no inline script in built assets.
- Path traversal attempts against static asset server rejected.
- Tauri capability config test verifying absence of shell/fs permissions.
- Remote-mode misconfiguration (non-loopback without TLS/auth) fails to start with clear error.
