# Recovery and Resilience

This document defines failure scenarios, expected product behavior, and user recovery procedures.
Recovery features must be tested, not only documented.

## 1. Recovery Principles

1. Never silently discard user data, especially credentials and keys.
2. Fail closed on trust decisions (host keys, permissions) and fail clearly on recoverable errors.
3. Keep the old state recoverable when performing destructive migrations (key rotation, restore,
   vault format upgrade).
4. Provide actionable UI/CLI errors with the next step.
5. Document what is impossible: without password/recovery key/backup, encrypted data cannot be
   decrypted.

## 2. Failure Matrix

| Failure | Impact | Detection | Recovery |
| --- | --- | --- | --- |
| Forgot master password, recovery key available | Vault locked | Unlock failure | Use recovery key → set new password → new recovery key |
| Forgot master password and recovery key | Vault data unrecoverable | Unlock failure | Restore from encrypted backup (if known passphrase); otherwise create new vault and re-import credentials; document loss clearly |
| Wrong backup passphrase | Backup unusable | Restore failure `backup_invalid_password` | Retry with correct passphrase |
| Corrupted vault header (`vault.mvh`) | Vault cannot unlock | Parse/validation failure `vault_corrupted` | Restore `vault.mvh` + data from backup; never overwrite corrupted file automatically; `messh doctor` guidance |
| Corrupted vault record | One credential unusable | AEAD failure for record | Report record id/type; restore from backup/sync copy or re-import credential; unaffected records remain usable |
| Corrupted SQLite DB | App cannot load data | Open/integrity check failure | Move aside, run `messh doctor`, restore from encrypted backup or sync non-secret config; SQLite recovery tooling guidance |
| Disk full during write | Write fails | IO error | Transaction rolls back; atomic vault write leaves old file; free space and retry; no partial vault |
| Crash during key rotation | Rotation incomplete | Rotation journal state on startup | Resume or roll back to old generation using intact old header; verify all records |
| Crash during vault format migration | Migration incomplete | Migration marker/version | Restore old file from backup copy; migration writes atomically after verification |
| Daemon crash/restart | Live sessions lost; UI disconnected | Connection failure/daemon restart | Restart daemon; sessions cannot be restored (SSH limitation); workspace layouts intact; reconnect hosts manually/new sessions |
| Frontend crash/disconnect | Only that frontend's view lost | Socket close | Reopen/attach; daemon sessions continue; output replay from buffer/gap notice |
| Network interruption during SSH session | Connection fails | SSH error/keepalive timeout | Session enters failed/disconnected; create new connection; no input replay; remote process may continue depending on server/shell |
| Host key changed | Connection blocked | `host_key_mismatch` | Verify server fingerprint out-of-band; replace trust explicitly if legitimate; investigate if unexpected |
| Lost/stolen device | Credentials at risk | User reports loss | Rotate affected SSH credentials on servers; remove device from sync; encrypt? device vault may be protected by Argon2id but rotate vault key and re-enroll remaining devices; document device removal is not revocation |
| Sync network/provider outage | Sync paused | Provider health check errors | Local work continues; retry with backoff; state remains consistent |
| Sync rate limit | Sync paused | 429/retry-after | Automatic backoff honoring provider headers; user runs sync later |
| Interrupted sync upload/download | Partial remote/unapplied local | Next list/verify | Immutable objects reused/reuploaded; local apply transaction rolls back; retry resumes |
| Sync corrupted remote object | Object unusable | AEAD/hash failure | Skip object, report `sync_remote_object_missing`/`sync_corrupted_object`; local data preserved; upload fresh revision or restore from backup |
| Sync conflict | Multiple versions | Merge detection | Conflict record + conflict copies; user resolves in UI; no silent loss |
| Sync rollback detected | Remote appears older | Checkpoint comparison | `sync_rollback_detected`, blocks automatic apply; user investigates provider account and explicitly re-trusts if intentional |
| Provider account lost | Remote sync data unavailable | Provider auth/list failure | Reconfigure provider/new storage; upload local encrypted state; old remote irrelevant |
| Provider migration | Need new storage | User action | Export local state to new provider (encrypted objects); keep old until verified |
| Extension crash | Extension features unavailable | Process exit | Isolated error; daemon continues; restart/re-enable extension manually |
| Extension hangs/floods | Resource use | Timeout/limits | Killed by supervisor; pending requests fail; user notified |
| Extension permission overgrant | Excess access | Audit/review | Revoke permissions immediately; rotate credentials if suspicious; audit log review |
| nxa unavailable/misbehaving | AI features unavailable | Adapter error | Core SSH client unaffected; disable extension; use mock/testing only for development |
| Lost recovery key paper | Cannot reset password if forgotten | N/A | Generate/confirm a new recovery key while unlocked (`vault recovery regenerate`); store securely |
| Forgotten recovery key but password known | Reset still possible via password | N/A | Set new password and regenerate recovery key |
| Web port/bind failure | `messh web` fails | Startup error | Choose another port/config; IPC/CLI/TUI/desktop unaffected |
| CLI cannot find daemon | Commands fail | Connection error | Start daemon or use embedded mode (`--embedded` where supported); check `MESSH_RUNTIME_DIR` |
| OAuth token revoked/expired | Provider auth fails | Provider 401 | Re-authenticate provider; old token remains secret and is replaced |
| Keychain unavailable | Keychain unlock fails | Keychain error | Fall back to master password; vault untouched; disable/fix keychain |

## 3. Backup Policy Guidance

- Create an encrypted backup before vault key rotation, format migration, or large imports, and
  periodically for disaster recovery.
- Store backups offline/separately from the device; the backup passphrase must be remembered
  independently.
- Sync is not a backup: a provider compromise/deletion or accidental destructive change can affect
  all devices; backups protect against this.
- Recovery key should be stored separately from the device and password.

## 4. CLI Recovery Commands

Planned commands:

```text
messh doctor                     # environment, paths, DB integrity, vault header, permissions, socket
messh vault recover              # unlock with recovery key and set new password
messh vault recovery regenerate  # create new recovery key while unlocked
messh vault backup --output <file>
messh vault restore --input <file>
messh sync status|conflicts|resolve
messh sessions list|terminate
```

All commands respect non-interactive TTY rules, never accept passwords as arguments, and provide
clear exit codes.

## 5. Recovery Testing Requirements

Tests must simulate:

- Wrong password/recovery key/backup passphrase, truncated/corrupted files, tampered ciphertext.
- Interrupted key rotation at batch boundaries and interrupted migrations (rollback/resume).
- Daemon crash/SIGKILL during session activity and database writes (WAL recovery).
- Sync interruption at object upload, head write, download, and local apply boundaries; corrupted
  remote objects; rollback detection and new-device checkpoint limitation.
- Recovery-key reset preserving records and invalidating the old recovery key.
- Backup/restore round-trip including restoring over existing state with safety backup.
- Corrupted record isolation: failure of one record does not break unrelated records or startup.
