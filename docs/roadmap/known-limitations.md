# Known Limitations

## 1. Current Repository Baseline

The repository currently contains documentation only (plus `LICENSE`). No application code,
tests, build scripts, or packaged artifacts exist yet; the limitations below are either present
baseline facts or documented product/design constraints for the upcoming implementation. Update
this file as tasks complete and real behavior is verified; remove limitations only with evidence.

- No implementation exists: all functional requirements are pending G0–G15.
- Toolchain note: Rust is not installed in the observed environment (Node/pnpm/git/SQLite present);
  setup is required before G0-T05.
- No tests have been run; performance/security/reliability claims are targets/plans, not
  measurements.
- GitHub Gist, Google Drive, and nxa live-integration behaviors have not been verified; adapters
  and interface inspection are planned (G8/G9/G12) and capability flags must be updated from
  measured behavior.

## 2. By-Design Beta Limitations

### Interfaces and Platforms

- Web/remote access is loopback-only by default; remote access requires explicit configuration
  with TLS and authentication and is disabled unless configured. No hosted sync/web service is
  offered.
- TUI terminal rendering uses a vt100-compatible emulator (for example vt100/tui-term) and may not
  implement every terminal extension or sixel/Kitty graphics protocol; advanced escape sequences
  may be ignored. Graphical terminals use xterm.js and inherit its supported feature set.
- Mobile browsers render reduced responsive layouts for basic operations; full terminal use on
  mobile devices is not guaranteed.
- Only macOS ARM64, Linux x86_64, and Windows x86_64 are release targets when CI passes; other
  architectures are best-effort until tested.
- No automatic background updates in beta unless an updater is later implemented and reviewed;
  desktop packages may be unsigned where signing credentials are unavailable, with OS warnings
  documented. Checksums are provided.
- Initial UI language is English; Simplified Chinese, Traditional Chinese, and Japanese are
  reserved but not delivered in beta unless translation work completes. Full RTL locale support is
  not promised.
- Accessibility targets WCAG 2.2 AA and automated/manual checks, not formal certification; TUI
  accessibility depends on the user's terminal emulator/screen reader. Screen-reader terminal mode
  has performance tradeoffs and may not announce dynamic content as promptly as native apps.
- Local terminal panels are not interchangeable across all frontends (for example web lacks local
  shell execution); workspace placeholders show unavailable panels.

### SSH and Files

- Native SSH engine is russh-based; an OpenSSH backend interface is reserved but not implemented
  in beta. Behavior may differ from OpenSSH for uncommon algorithms/extensions; algorithm support
  is documented and configurable.
- Hardware-backed/non-exportable credentials depend on platform/agent support; they cannot be
  backed up/exported by design. Some PKCS#11/smartcard features may remain reserved unless
  implemented per requirements.
- Agent forwarding is disabled by default and must be explicitly enabled with a warning; remote
  agent socket exposure is inherently risky if the remote host is compromised.
- Remote port forwarding binds loopback by default; non-loopback binds require explicit
  configuration and are restricted to the configured allowed-bind list.
- SFTP client supports the documented core operations; server-specific extensions, ACLs, and
  advanced file management (for example full recursive sync) are not included unless listed in
  scope.
- Remote file editing conflict detection compares known content/revision; concurrent changes made
  without detectable metadata may rely on user confirmation; no real-time collaborative editing.

### Vault and Cryptography

- Vault encryption relies on Argon2id + XChaCha20-Poly1305 and OS randomness; local data security
  also depends on OS account/file permissions and endpoint security. A compromised unlocked
  session/endpoint can access decrypted secrets in memory.
- Master password/key recovery requires the generated recovery key; losing both password and
  recovery key makes data unrecoverable (by design).
- Memory zeroization is best-effort; OS paging, core dumps, swap, and crash reporters can retain
  process memory. Users should use encrypted swap/full-disk encryption on their devices.
- Removing a device from sync does not revoke SSH keys already copied to that device or previously
  synchronized ciphertext; affected keys must be rotated on servers. Remote storage history/GC
  retention may retain old ciphertext until provider retention/GC completes.
- Vault backup archives must be stored securely by the user; backup passphrase strength governs
  archive security independently of vault password changes.
- Sync rollback detection is limited for newly enrolled devices without a trusted checkpoint;
  providers without revision history/atomic writes have reduced forensic evidence.

### Synchronization

- No official hosted sync server in beta; users bring their own local folder, GitHub Gist,
  Google Drive, or WebDAV storage. Provider availability, quotas, rate limits, and API changes are
  outside messh's control.
- GitHub Gist lacks reliable compare-and-swap/atomic multi-file updates; messh uses per-device
  heads and immutable objects to avoid cross-device write races, but exact provider semantics
  must be verified; secret Gists are not private encrypted storage and content must be assumed
  potentially public (only ciphertext is stored).
- Google Drive OAuth requires user-provided/registered OAuth client configuration and may be
  subject to Google verification/consent-screen/distribution restrictions; minimal scopes limit
  functionality to app data/created files. Live-service behavior is not tested in normal CI.
- WebDAV server behavior (ETag/preconditions/atomicity) varies; messh probes capability and does
  not claim stronger guarantees.
- Sync conflicts are resolved manually for credentials/known hosts and can require user action for
  other entities; no CRDT/real-time presence/collaboration. Deletion conflicts preserve recoverable
  copies, which may leave extra objects until GC.
- Sync category exclusions are supported, but excluded data will not appear on other devices;
  device-local items (tokens, permission grants, hardware/agent secrets) are never synchronized.
- Synchronization of large vaults is bounded by provider file sizes/request limits and chunking;
  manifests and object chains grow until GC/snapshots (snapshots reserved, not required in beta).
- No recovery from a completely lost remote provider account beyond reconfiguring a provider and
  re-uploading local encrypted state; deleted remote objects cannot be recovered from messh.

### Workspace, Themes, and Customization

- Workspace files restore layout/panel definitions, not live sessions; terminals reconnect only
  via explicit user action unless an opt-in auto-connect setting is enabled. Restored panels on
  other devices may show unavailable placeholders for missing hosts/extensions.
- Responsive collapse does not rewrite saved desktop layouts automatically; saving from a smaller
  viewport requires explicit confirmation/Save As to avoid overwriting desktop layouts.
- Themes are declarative JSON; no custom CSS/JavaScript/HTML or external font fetching. Fonts must
  be installed locally or bundled; missing fonts fall back to design system stacks. Custom themes
  failing contrast checks show warnings.
- Community theme marketplace/curation is future/reserved; no gallery in beta. Current built-in
  themes are dark/light app and terminal themes.
- Shortcuts configurable, but browser/OS key interception can prevent some chords (especially
  system-reserved combinations); conflicts are reported and rebindable. TUI leader prefix is
  configurable; double-leader sends the literal key.
- Snippets parameter substitution is intentionally simple (`{{name}}` placeholders); no scripting
  language or conditional logic. Execution always requires explicit action/confirmation.

### Extensions and nxa

- Extensions are declarative/out-of-process under the official protocol; arbitrary native code,
  in-process plugins, unrestricted shell/filesystem/network access, and full UI markup are not
  supported. Extension UI is a constrained component set rendered by the trusted shell.
- No extension marketplace/registry, auto-update, or automatic installation in beta; packages are
  installed from local files with digest validation and explicit permissions. Signed publisher
  identities/registry trust are out of scope.
- Extension permissions are device-local and not synchronized; granting on one device does not
  grant on others. Revocation stops future access but cannot erase data an extension already
  legitimately received while authorized.
- nxa integration depends on actual available nxa interfaces. If unavailable, only the adapter
  contract, mock integration, and documented blocker exist; standalone SSH functionality does not
  depend on nxa and is not reduced by its absence.
- nxa/AI actions are limited to explicitly granted scopes and user approval for commands; no
  autonomous credential access, no bypass of host-key verification, and remote content is treated
  as untrusted prompt-injection material. Model/provider behavior and availability are external.

### Development and Supply Chain

- Cross-platform support is claimed only for targets whose builds/tests pass in CI; packaging may
  lack code signing/notarization without authorized credentials, and Linux distribution formats
  vary.
- Automated dependency/fuzz/property tests are planned and will run in CI where tooling/platform
  permits; no guarantee of exhaustive vulnerability freedom. Reporting/security process details
  will be finalized in G15.
- Performance targets will be set only after recorded measurements; until then, no latency,
  throughput, or memory numbers are promised.

## 3. Reserved/Deferred Beyond Public Beta

Deferred features are listed in [../product/scope.md](../product/scope.md) §2–§3 (for example
S3/Dropbox/OneDrive/Git/self-hosted sync providers, extension marketplace, additional nxa
integrations, mobile apps, advanced collaboration, auto-update infrastructure, and further
localization). They are not commitments and require separate design/ADR/security review before
implementation.
