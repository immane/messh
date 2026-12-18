# User Workflows

Each workflow lists actor, preconditions, primary steps, failure paths, and observable acceptance
behavior. Error codes refer to [../specifications/api.md](../specifications/api.md).

## W1 — First Run and Vault Setup

**Actor:** Any user. **Preconditions:** Fresh install; no vault exists.

1. User opens desktop, web, or TUI, or runs `messh vault init`.
2. Application explains the local-first model and that the master password cannot be recovered
   without a recovery key.
3. User sets a master password (strength meter; no password sent anywhere).
4. Core generates a random 256-bit VMK, derives a KEK with Argon2id, wraps the VMK, writes
   `vault.mvh`, and offers optional OS keychain unlock and auto-lock settings.
5. Core displays a generated recovery key once and requires the user to confirm it was saved.
6. Vault enters the Unlocked state.

**Failure paths:** Password too short (policy warning/block configurable with minimum strength),
disk write failure (no partial vault file; report error), keychain unavailable (continue without
keychain), user skips recovery key (explicit warning and confirmation).

**Acceptance:** After restart, `messh vault unlock` unlocks the same vault; wrong password fails
with `vault_invalid_password`; the recovery key unlocks the vault and permits a password reset.

## W2 — Add Host and Connect with a Key

**Actor:** Maya. **Preconditions:** Vault unlocked; private key file available.

1. User imports or creates an identity. Key import parses the key locally, detects whether it is
   passphrase-protected, stores the private material encrypted in the vault, and stores public
   metadata in the identity record.
2. User creates a host referencing the identity; host fields include hostname, port, username,
   group, tags, and optional profile.
3. User selects Connect. Core creates a session and moves through `Connecting →
   VerifyingHost → Authenticating → Connected`.
4. If the host is unknown, the UI shows hostname, key type, and SHA-256 fingerprint and asks for
   explicit trust.
5. Authentication succeeds; a PTY is allocated and an interactive shell starts.
6. Session appears in session list and terminal pane.

**Failure paths:** DNS/network error (`ssh_network_error` with host/port), auth failure
(`ssh_auth_failed`, no credential echo), encrypted key with wrong passphrase (`key_passphrase_invalid`),
unsupported key type (`identity_unsupported`), user rejects fingerprint (`host_key_rejected`,
session closes cleanly).

**Acceptance:** A real OpenSSH server accepts the connection through CLI and at least one graphical
or TUI frontend; keys are never logged or returned by `GET /api/v1/identities`.

## W3 — Host Key Changed (Security Critical)

**Actor:** Any user. **Preconditions:** Host previously trusted; server presents a different key.

1. Server sends a key whose type or SHA-256 fingerprint differs from the stored known-host record.
2. Core fails the verification step with `host_key_mismatch` and does not send credentials.
3. UI displays old and new fingerprints and an explicit warning; default action is Cancel.
4. Only an explicit, deliberate override (for example enabling an override action and confirming the
   hostname) updates the record and writes an audit entry. Changing a key never happens silently.

**Failure paths:** Headless CLI without an override flag exits non-zero with a clear message.

**Acceptance:** Integration test with a server fixture presenting a changed host key fails before
authentication; no password or signature is sent; override requires explicit action and is audited.

## W4 — Persistent Session Detach and Attach

**Actor:** Maya. **Preconditions:** Daemon running; session active.

1. User opens a shell in the TUI or desktop app; session is owned by the daemon.
2. User closes the frontend window. The daemon keeps the session `Detached`; remote command continues.
3. User opens the web UI or TUI, lists sessions, and attaches. Server sends control metadata and the
   retained output buffer from the client's cursor.
4. First attached client becomes input owner (or owner remains if another client is attached).
   Other clients observe unless ownership is transferred.
5. User terminates the session explicitly; state transitions to `Terminating → Terminated`, and
   resources are released.

**Failure paths:** Session output exceeded buffer retention while detached (client receives a `gap`
notification; session continues), SSH transport dropped (state `Reconnecting` only when policy
allows; no input replay; after failure state `Failed`), daemon crash/restart (sessions are gone;
UI shows that sessions cannot be restored and offers a new connection).

**Acceptance:** Closing a frontend does not kill the session; two clients can attach; input from a
non-owner is rejected; slow client cannot cause unbounded memory growth.

## W5 — SFTP Transfer and Remote Edit

**Actor:** Sam. **Preconditions:** Connected host; SFTP subsystem available.

1. User opens SFTP browser; listing loads asynchronously with pagination for very large directories.
2. User drags a local file into the remote directory. A transfer item appears with progress and
   Cancel.
3. On conflict with an existing path, user must choose overwrite/rename/cancel; destructive
   operations ask for confirmation.
4. User opens a remote text file; editor downloads it and records remote metadata (mtime, size,
   optional hash).
5. User saves. Core writes a temporary file in the same directory and performs an atomic rename
   where supported, after verifying the remote file has not changed; otherwise it reports
   `file_conflict` and shows a diff/options.

**Failure paths:** Network interruption (`transfer_interrupted`, retry resumes or restarts per
capability), permission denied, path traversal attempt rejected (`path_invalid`), symlink loops
detected, huge files exceed configured limit (explicit error).

**Acceptance:** Integration tests cover upload/download, interrupted transfer, size limits, path
traversal rejection, and concurrent modification detection.

## W6 — Synchronize via GitHub Gist

**Actor:** Maya. **Preconditions:** Two devices; vault exists on device A; GitHub access available.

1. On device A, user creates a personal access token with minimum Gist scope or completes the
   OAuth device flow. Token is stored in the vault, never in config or sync remote.
2. User creates or selects a secret Gist. The UI explains that secret Gists are not private
   storage and only ciphertext is uploaded.
3. Core writes device A's encrypted manifests and immutable encrypted objects.
4. On device B, user creates/opens a vault, enrolls the device using the enrollment flow (existing
   vault backup/passphrase or enrollment package), configures the same provider and Gist.
5. Device B pulls, lists all device heads, downloads objects, verifies integrity, merges changes,
   and shows a summary.
6. Both devices converge; any concurrent edits appear as conflict records or conflict copies.

**Failure paths:** Rate limit (`provider_rate_limited`, retry with backoff), network loss (local
state unchanged, resumable), corrupted remote object (hash/decrypt failure; object skipped and
reported, local copy preserved), concurrent manifest update (per-device heads avoid overwriting),
provider lacks CAS (documented; no claim of atomic multi-writer transactions).

**Acceptance:** Two independent instances synchronize encrypted hosts and keys without plaintext
leaving the device; conflicting edits preserve both versions; interrupted pull/push recovers.

## W7 — Synchronization Conflict Resolution

1. Sync detects that local and remote revisions descend from the same base and both changed.
2. For non-secret fields, three-way field merge runs when safe; for keys/credentials, no automatic
   merge occurs.
3. Core creates conflict copies and a conflict record; both versions remain usable.
4. UI lists conflicts with local/remote details; user chooses a winner or keeps both.
5. Resolution creates a new revision and resolves the record; audit entry written.

**Acceptance:** Test fixtures cover edit/edit, edit/delete, delete/delete, and key conflicts; no
version is silently lost.

## W8 — Vault Recovery and Restore

**Actor:** Jordan/Alex. **Preconditions:** Forgot password or lost device.

1. User chooses "Use recovery key" on the unlock screen or `messh vault recover`.
2. Core unwraps the VMK with the recovery key, then requires a new master password and rewraps the
   VMK (new KDF salt).
3. User is prompted to generate a new recovery key; the old one is invalidated.
4. On a new device, user restores from an encrypted backup file (`messh vault restore`) or syncs
   through a configured provider after enrollment.

**Failure paths:** Invalid recovery key (`vault_invalid_recovery_key`), corrupted vault file
(`vault_corrupted` with guidance), backup wrong passphrase (`backup_invalid_password`).

**Acceptance:** Recovery-key reset preserves all encrypted records; backup/restore round-trips
records; corruption of ciphertext or metadata is detected via AEAD failure.

## W9 — Snippet Insertion and Execution

1. User creates a parameterized snippet such as `systemctl status {{unit}}`.
2. User chooses **Insert** (types text into the terminal without Enter) or **Run** (requires
   preview/confirmation when the snippet is flagged destructive or was imported/synchronized).
3. Parameters are filled through a form; no shell interpolation occurs inside messh.
4. Execution writes the resolved text to the active session only if the client owns input.

**Acceptance:** Imported snippets never execute automatically; inserting never appends a newline;
destructive snippets show confirmation.

## W10 — Extension Installation and Permission Grant

**Actor:** Rin. **Preconditions:** A signed or local extension package and manifest.

1. User installs a declarative or executable extension; executable extensions are inactive until
   enabled.
2. Core validates the manifest, protocol version, and required capabilities.
3. UI lists requested capabilities with plain-language descriptions; default is deny.
4. User grants selected capabilities, optionally scoped to hosts or sessions and time-limited.
5. Extension starts out of process; handshake negotiates protocol version and granted capabilities.
6. Requests outside granted capabilities fail with `permission_denied`; revocation terminates
   in-flight requests and denies future calls.

**Acceptance:** Security tests verify default deny, scope enforcement, revocation, malformed
messages, oversized messages, and crash isolation.

## W11 — nxa Authorized Remote Inspection

**Actor:** Sam. **Preconditions:** nxa extension enabled with explicitly granted capabilities;
user has a connected host.

1. User opens the nxa panel and selects a host/session scope. A time-limited capability grant is
   shown for confirmation.
2. nxa requests `hosts.inspect` and opens a dedicated exec channel or isolated session (not the
   user's interactive shell by default).
3. Remote output is returned as untrusted content. Any command execution request is presented to
   the user for approval with exact command and target host.
4. User approves; core executes and records an audit event (actor, capability, host, command,
   decision, exit status; secrets redacted).
5. User revokes the grant or it expires; subsequent requests are denied.

**Failure paths:** Prompt injection in remote output attempts to request new capabilities — the
core ignores content-originated permission requests; approval only comes from the user's explicit
UI action. If nxa interfaces are unavailable, the mock adapter exercises the same contract.

**Acceptance:** nxa never receives raw keys/passwords; unapproved commands are denied; audit
records exist; cancellation stops an in-flight operation.
