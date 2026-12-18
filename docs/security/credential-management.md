# Credential Management

## 1. Credential Inventory

| Credential | Storage | Exportable | Syncable (default) | Notes |
| --- | --- | --- | --- | --- |
| Master password | Never stored | No | No | Used transiently for Argon2id KEK derivation |
| Vault Master Key | Wrapped in `vault.mvh`; plaintext only in locked memory when unlocked | Wrapped only | Backup/encryption metadata only | Root of vault crypto |
| Recovery key | Shown once to user; wrapped copy in vault envelope | User-held copy | No | Unwraps VMK for password reset |
| SSH private keys (software, exportable) | Vault encrypted record | Explicit export with confirmation | Configurable category | Import/export support via vault |
| Encrypted private key passphrases | Vault encrypted record | No (secret) | With identity if credential sync enabled | Never logged |
| Passwords for servers | Vault encrypted record | No | Configurable category | Never in host rows/config |
| SSH agent / hardware-backed identities | External agent/device; metadata only locally | Never | Metadata only | Non-exportable, unresolved on other devices |
| Public keys | Identity metadata | Yes | Yes | Public data |
| Known-host keys/fingerprints | Local DB (security-sensitive) | Via backup | Configurable; conflicts never auto-accepted | Trust decisions |
| Sync provider OAuth tokens / PATs | Vault encrypted record referenced by provider config | No | No | Never in config or remote storage plaintext |
| Backup passphrase | User-chosen per backup | No | No | Encrypts backup archive |
| Extension secrets/settings | Extension settings are non-sensitive; secrets via vault-backed capability APIs (reserved) | No | No | No raw vault keys to extensions |
| nxa/extension capability grants | Local DB | No | No (device-local) | Not credentials but security-sensitive grants |

## 2. Rules

1. **No plaintext secrets at rest:** private keys, passwords, passphrases, tokens, recovery keys, and
   provider credentials exist only encrypted in vault records or transiently in locked memory.
2. **No secrets in config/logs/errors:** `config.toml`, logs, tracing fields, API errors, events,
   audit records, crash diagnostics, and sync metadata never include secret material.
3. **No raw secret APIs for frontends:** frontends receive metadata (fingerprint, algorithm,
   comment, has_passphrase, identity kind) and perform actions through typed endpoints.
4. **No secrets to extensions:** extensions call capabilities (for example `remote.exec`), never
   retrieve keys/passwords. No agent socket access is granted to extensions.
5. **No command-line secrets:** CLI never accepts passwords/private keys as arguments. Use
   interactive prompts (TTY), OS agent, or the vault.
6. **Least privilege:** provider tokens use minimum scopes; Gist uses fine-grained tokens/`gist`;
   Google Drive uses `drive.appdata` where possible.
7. **Explicit confirmation:** exporting an exportable private key requires vault unlock, explicit
   user confirmation, and an audit entry. Non-exportable credentials cannot be exported at all.

## 3. Identity Kinds

| Kind | Secret location | Export behavior | Sync behavior |
| --- | --- | --- | --- |
| `password` | Vault record (server password) | Not exportable as file | Configurable with credentials category |
| `private_key` (software) | Vault record (key + optional passphrase) | Explicit export of OpenSSH/PEM format when unlocked | Configurable; encrypted in sync object |
| `private_key_encrypted` | Vault record preserves encryption/passphrase handling | Export of original encrypted key possible via explicit action | Configurable |
| `external_key_file` | Local path reference; passphrase optional in vault | Path reference not exported as secret; key file contents only if user imports it | Reference only; other devices need their own copy or import |
| `agent` | External agent; metadata only | Never | Metadata only |
| `hardware` | External device/PKCS#11/SK; metadata only | Never | Metadata only |
| `certificate` | Public cert + vault key reference | Public cert yes; key per key rules | Cert metadata/key per key category |

Hosts reference identity IDs; secrets are not duplicated into host rows. Multiple hosts can reuse
one identity. Deleting an identity referenced by hosts requires confirmation and either updates or
blocks pending connections with clear errors; existing sessions continue.

## 4. Import

- Private key import parses locally using `ssh-key`; detects key type, public key, fingerprint,
  encryption status, and comment.
- Encrypted keys prompt for passphrase; the import validates the passphrase by test decrypt/sign
  where safe, without logging it. The user chooses whether to store the passphrase in the vault for
  convenience or prompt per connection (default store encrypted).
- Key types unsupported by the selected SSH backend produce a clear `identity_unsupported` warning
  at import or connection time; no silent fallback.
- Imported keys are stored encrypted; plaintext temporary buffers are zeroized where practical.
- Malicious key files are untrusted parsers' input: size limits (for example 1 MiB), bounded parsing,
  no shell execution, clear parse errors.

## 5. Use During Connection

1. Session manager requests authentication material from vault via typed handle only for the
   connection attempt.
2. SSH engine receives secret bytes/handle directly; they never pass through event payloads, logs,
   or the API response.
3. Keyboard-interactive prompts are routed to the requesting client with bounded timeout; responses
   are sent back and not echoed/stored unless the user explicitly chooses to store a password in the
   vault.
4. On auth failure, only generic `ssh_auth_failed` with safe details is returned.
5. Secret buffers are zeroized/dropped after use where practical.

## 6. Rotation and Revocation

- **Password change:** changes master password (rewraps VMK), does not rotate record keys.
- **Vault key rotation:** new VMK, re-encrypts records and derives new sync keys; requires re-enrolling
  other devices and uploading new objects; old remote ciphertext remains until GC/deletion by user.
- **Credential rotation on servers:** messh can store a new password/key for a host, but rotating the
  credential on the remote server is an external action. Document a checklist for compromised hosts
  or devices.
- **Device removal (sync):** removes device from sync device list; does **not** revoke keys already
  copied to that device. Users must rotate affected SSH keys/passwords on servers and perform vault
  key rotation if the device was compromised.
- **Extension permission revocation:** immediate; not credential rotation.

## 7. Backup and Export

- Encrypted vault backup includes encrypted records and vault envelope; protected by a separate
  backup passphrase (Argon2id + XChaCha20-Poly1305).
- Non-sensitive configuration export excludes all secret fields and references; it is documented
  that credentials/identities requiring secrets must be re-imported or restored from encrypted
  backup/sync.
- Private key export produces a file only through explicit unlocked action; file written with 0600
  and user-selected path, with warning and audit entry. Hardware/agent/non-exportable identities
  cannot be exported.

## 8. Memory Hygiene

- Use `secrecy`/`zeroize`; avoid unnecessary copies and serialization of secret types; disable Debug
  output for secrets.
- Attempt memory locking when available; document that guaranteed erasure is not possible across
  OS/compiler/runtime behavior (swapping, copies, allocator reuse).
- Clear decrypted caches on vault lock; drop per-connection secrets promptly.

## 9. Audit and Logging

Audit events record actions, actor, target identifiers, outcome, and timestamps — never secret
values. Examples: vault init/unlock failure counts (without password), password change, key
rotation, key export, recovery use, host-key override, extension grant/revoke, nxa command approval,
destructive SFTP operations, provider credential changes.

Logging rules:

- Tracing filters redact fields named/typed as secret; never log request bodies that may contain
  passwords (login body fields are excluded).
- Error details for authentication/network failures exclude credential content.
- Test suites scan logs/DB/API responses for fixture secrets to prevent regressions.
