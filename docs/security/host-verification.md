# Host Verification

## 1. Principles

1. Host key verification is always enabled. There is no setting to disable it.
2. Unknown host keys require explicit trust (default policy `ask`).
3. Changed host keys always fail before authentication credentials are sent.
4. Changed keys are never silently accepted or auto-updated.
5. Host trust decisions are security-sensitive and audited; they are never auto-merged during sync.

## 2. Fingerprints and Representation

- Store host key type (for example `ssh-ed25519`, `ecdsa-sha2-nistp256`, `ssh-rsa`,
  `sk-ssh-ed25519@openssh.com` when supported), public key bytes, and SHA-256 fingerprint encoded in
  standard OpenSSH `SHA256:<base64-no-padding>` form.
- Display hostname, port, key algorithm, and SHA-256 fingerprint in prompts and known-host lists.
- Known host entries keyed by hostname/port and key type; multiple keys per host are tracked
  (servers can present multiple host key algorithms). A connection succeeds if the presented key
  matches a trusted entry of the same algorithm.
- Optional global trust scopes (hostname+port exact match default; wildcard/hashed known_hosts
  import rules mapped explicitly). Default: exact hostname and port match. Non-default ports are part
  of the identity.

## 3. Verification Policy

Configuration values:

- `security.host_key_policy = "ask"` (default): prompt for unknown keys; reject mismatches.
- `security.host_key_policy = "strict"`: reject unknown keys (import/UI trust required before
  connecting); reject mismatches.
- `security.host_key_policy = "accept-new"` (opt-in, documented TOFU convenience): automatically trust
  previously unknown host keys on first connection, still reject changes. Never silent acceptance of
  changed keys.

Policy is applied per connection by the core verifier; the SSH engine cannot bypass it. Headless CLI
uses the same store and policy; without a TTY, unknown hosts fail unless `accept-new` is explicitly
configured or a trust command/flag (`messh hosts trust ...`) was used beforehand.

### Unknown Host Flow

1. Handshake yields host key. Lookup in known hosts returns none.
2. If policy is `ask` and interactive prompt is available: UI/CLI shows hostname, port, algorithm,
   SHA-256 fingerprint, and explanation. The user explicitly accepts or rejects.
3. On accept: store known-host record with source `user_prompt`, timestamp, and audit entry
   (`host_key_trusted`). Proceed to authentication.
4. On reject/timeout/cancel: fail `host_key_rejected`; close connection before auth.
5. `strict` fails `host_key_unknown`; `accept-new` stores with source `tofu` and proceeds.

### Changed Host Key Flow

1. Present key differs from stored key(s) for the host/port.
2. Immediately fail with `host_key_mismatch`; **no credentials are sent**. Do not offer "always
   accept all changes" or automatic retry.
3. UI displays both stored and presented fingerprints and warns of possible MITM or server rebuild.
4. Resolution requires explicit user action:
   - Cancel (default), or
   - Verify out-of-band and explicitly replace the stored key (`messh hosts trust --replace` with
     confirmation in UI). In graphical/CLI interactive flows, require confirmation naming the host
     and both fingerprints; optionally require typing the hostname for high-risk override.
5. Replacement updates known-host record, writes audit entry `host_key_replaced` with old/new
   fingerprints, and records previous key history (not trusted for auth).
6. Failed/rejected mismatch attempts are emitted as events with safe details and audited
   (rate-limited to avoid log flooding).

The core verifier returns `Mismatch { stored, presented }`; the session state moves to `Failed`
unless the user completes the explicit override flow before a new connection attempt.

## 4. Known Hosts Storage

- Stored in SQLite `known_hosts` and `known_host_events` tables (see data model), not in a plaintext
  OpenSSH known_hosts file by default.
- Fields include id, hostname, port, key_type, public_key, fingerprint_sha256, status
  (`trusted`, `revoked`, `replaced`), source (`user_prompt`, `import`, `tofu`, `sync`), first_seen,
  last_seen, revision.
- Import from OpenSSH `known_hosts` supports plain entries and hashed hostnames (`|1|...`) by
  matching lookups; imported entries are marked with source and require user confirmation or an
  explicit import command. Unparsable lines are reported, not silently skipped.
- Export of non-sensitive configuration may include trusted host keys (public data) if selected;
  backups include full known-host state.

## 5. Sync Interaction

- Known hosts are security-sensitive: synchronization may carry them only when explicitly enabled.
- If two devices hold different keys for the same hostname/port, sync MUST NOT auto-accept either
  as a replacement. It creates a conflict record (`host_key_conflict`) and both entries remain
  visible; connections to that host fail with `host_key_conflict` or `host_key_mismatch` until the
  user explicitly resolves the trust decision on that device.
- Trust decisions are recorded as explicit user actions with device id and timestamp. A synced
  trusted key from another device never becomes trusted locally without local confirmation unless
  the user opted into syncing trust decisions and the key matches the existing trusted key.
- Synced removal/revocation of a known host is a conflict/decision, never silently deletes a local
  trust record.

## 6. Security Properties and Limitations

- Protects against MITM on subsequent connections once a key is trusted; first connection TOFU can
  be MITM'd if the user accepts an incorrect fingerprint. Prompts show fingerprints so users can
  verify out-of-band (provider console, admin).
- `accept-new` lowers first-connection protection; it is opt-in and documented.
- Host key algorithm preferences come from `russh`/server negotiation; weak/deprecated algorithms
  are disabled where the library allows. Unsupported key types produce clear errors.
- Server reinstall/key rotation requires explicit user replacement; no automatic recovery.
- Wildcard host patterns are not trusted by default.

## 7. CLI and API

- CLI: `messh hosts trust <host> [--port N]` (interactive or with fingerprint verification input),
  `messh hosts known-hosts list|remove`; never accept unverified `--yes` without explicit host and
  fingerprint match in automation. Scripts should pre-trust via an explicit command with fingerprint
  verification rather than disabling verification.
- API: known-host endpoints return metadata/fingerprints (public). Host-key prompt events expose
  details plus a prompt id; responding accepts/rejects with explicit action. No endpoint disables
  verification.
- Error codes: `host_key_unknown`, `host_key_rejected`, `host_key_mismatch`, `host_key_conflict`.

## 8. Testing Requirements

- Fixture SSH server with generated host keys:
  - Unknown host with `ask` accept/reject/cancel/timeout.
  - Unknown host with `strict` and `accept-new`.
  - Changed key fails before auth (assert no password/key auth attempt reaches the server).
  - Explicit replacement records audit and old/new history.
  - Multiple algorithms for the same host.
  - Non-default ports treated as distinct identities.
  - OpenSSH known_hosts plain + hashed import.
  - Sync conflict on differing known-host keys never auto-resolves.
  - CLI non-interactive unknown host failure and pre-trust flow.
- Fuzz tests for known-host parsing/import; malformed records rejected safely.
