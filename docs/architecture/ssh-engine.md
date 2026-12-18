# SSH Engine

## 1. Scope

The SSH engine provides a transport abstraction and a native Rust backend using `russh`. It handles
connection establishment, host verification integration, authentication, interactive shells with
PTYs, non-interactive command execution, SFTP, keepalive, cancellation, and future forwarding/jump
host capabilities. It must not leak backend-specific types to the rest of the core.

## 2. Abstraction

```rust
#[async_trait]
pub trait SshBackend: Send + Sync {
    fn id(&self) -> BackendId; // "russh", later "openssh"
    async fn connect(
        &self,
        target: ConnectTarget,
        verifier: Arc<dyn HostKeyVerifier>,
        cancel: CancellationToken,
    ) -> Result<Box<dyn SshConnection>, SshError>;
}

#[async_trait]
pub trait SshConnection: Send {
    async fn authenticate(
        &mut self,
        attempts: &[AuthMethod],
        prompts: Arc<dyn InteractivePromptHandler>,
        cancel: CancellationToken,
    ) -> Result<(), SshError>;
    async fn open_shell(&self, pty: PtyRequest) -> Result<Box<dyn ShellChannel>, SshError>;
    async fn execute(&self, request: ExecRequest) -> Result<ExecResult, SshError>;
    async fn open_sftp(&self) -> Result<Box<dyn SftpClient>, SshError>;
    async fn keepalive(&self) -> Result<(), SshError>;
    async fn disconnect(self: Box<Self>) -> Result<(), SshError>;
}
```

`ConnectTarget` contains hostname, port, optional bind/proxy settings, username, and timeouts.
`AuthMethod` is a typed enum carrying references to vault secret handles, agent identities, or
keyboard-interactive configuration. Secrets are resolved only at the point of authentication and
never embedded in logs/events.

`HostKeyVerifier` is implemented by the core known-hosts policy and receives hostname, port, key
type, and public key bytes/fingerprint, returning `Trusted`, `Unknown` (with prompt outcome),
`Rejected`, or `Mismatch`. The engine never decides on its own to skip verification.

## 3. Connection Sequence

1. **Start:** Emit `Connecting`. Validate host input. Resolve network target.
2. **Connect transport:** Open TCP (IPv4/IPv6, configured port) with connect timeout and cancellation.
   Defer protocol banner/version logging to debug without host secrets.
3. **Key exchange:** During handshake, receive server host key. Before completing trust-dependent
   authentication, call `HostKeyVerifier`.
   - Unknown host: policy prompts user (`ask` default) or fails (`strict`); on explicit trust, store
     known-host entry with first-seen metadata and audit record.
   - Mismatch: always fail with `host_key_mismatch` before sending any credentials; never
     auto-update. An explicit override path requires deliberate user action (UI confirmation or
     CLI `--accept-changed-host-key` with explicit host match) and writes an audit record.
4. **Authenticate:** Try configured methods in order until success or exhaustion. See §4.
5. **Open channel:** For shell sessions, request PTY (`TERM`, cols, rows, modes, UTF-8 environment
   where supported), then request shell. Set environment variables only if configured and accepted by
   the server.
6. **Active:** Emit `Connected`, attach I/O tasks to session manager, start keepalive.
7. **Disconnect:** Close channels, send disconnect reason, close TCP. Cancellation at any step aborts
   and cleans up.

## 4. Authentication

Supported methods (G1):

- **Password:** secret resolved from vault handle.
- **Public key (unencrypted/exportable or vault-stored encrypted):** key parsed via `ssh-key`;
  passphrases resolved as a separate secret; signing performed in process without logging key
  material.
- **Passphrase-protected private key:** decrypt in memory, zeroize where practical; wrong passphrase
  returns `key_passphrase_invalid` and prompts retry within bounded attempts.
- **SSH agent:** connect to `SSH_AUTH_SOCK` on Unix or OpenSSH agent pipe/Pageant-compatible agent on
  Windows where supported. Agent identities are listed by public key metadata; signing delegated to
  agent.
- **Keyboard-interactive:** core surfaces prompts to the requesting client through a bounded prompt
  flow (request/response over API/events), never logging responses. Automatic non-interactive mode
  fails clearly if prompts are required.
- **None** only when explicitly selected for servers that allow it.

Ordering and retry:

- Host/profile may configure ordered methods; default tries agent/public key (if identity),
  then password if configured.
- Authentication failures do not reveal whether a username exists beyond the server's own behavior.
- Bounded attempts (default 3 or configured count) with cancellation; failed attempts emit typed
  error events without credential content.

Host profile options: `identities`, `agent` toggle, `password` reference, `keyboard_interactive`
mode, `agent_forwarding` (default false, requires explicit config and confirmation).

## 5. Shell, PTY, and Resize

- PTY request includes terminal type (default `xterm-256color`, configurable), initial cols/rows,
  pixel dimensions if known (0,0 allowed), and encoded terminal modes.
- Terminal type is configurable; no secret data in environment.
- Resize sends SSH window-change; validated dimensions only.
- Output is raw bytes passed to the session ring buffer; the engine does not interpret terminal
  escape sequences.
- Input is raw bytes written to the channel in order; engine does not inject newlines or commands.
- Channel close/EOF maps to session terminal state with exit signal if available.

## 6. Non-Interactive Execution

- `exec` opens a channel and executes a command via the SSH exec request without a PTY by default.
- Returns streams for stdout and stderr separately (bounded queues, backpressure) and an exit
  outcome (exit status or signal).
- Supports cancellation: sends channel close/signal where possible and closes the channel; local
  task always terminates cleanly.
- Used by CLI `messh exec` and extension/nxa `remote.exec` capability. The capability layer applies
  its own approval and audit rules; the SSH engine only executes authorized requests.
- Command output is treated as untrusted data for UI/extension use.

## 7. SFTP

- SFTP subsystem opened over the same authenticated connection; multiple clients may open handles;
  all handles closed on session terminate.
- Operations: list (paged), stat/lstat, mkdir, rename, remove, chmod, symlink read/create where
  safe, upload/download streams with progress and cancellation.
- Path handling: normalize with explicit remote path rules, reject NUL bytes, and never treat
  `..` segments from untrusted lists as permission to escape a user-selected base where applicable;
  UI paths are absolute POSIX paths and surface errors from the server.
- Symlinks: include type in listings; operations default to not following symlinks for destructive
  actions unless the user explicitly targets the resolved path; detect loops with depth limits.
- Uploads write to a temporary file in the target directory (for example
  `.messh-tmp-<random>`) and rename atomically when the server supports it; otherwise a documented
  fallback prompts/notifies. Remote edits verify metadata before replace.
- Interrupted transfer leaves a temporary file removed best-effort; resume is supported only when
  provider/server semantics allow and is documented per case.
- Limits: maximum path length, listing page size, concurrent transfers (configurable, default 4),
  and file size warnings are enforced without unbounded memory (streams chunked).

## 8. Keepalive and Timeouts

- Keepalive interval (default 30s) sends an SSH keepalive; configurable `keepalive_interval_secs`
  (0 disables where the server permits, with documented reliability tradeoff). Three missed
  responses mark the connection failed.
- Connect timeout 15s default; auth timeout 30s default (cancelable).
- Idle timeout is not applied to interactive sessions by default; optional keepalive failure
  handling marks session failed.
- Graceful disconnect sends SSH disconnect message with a bounded flush timeout.

## 9. Errors

Typed `SshError` variants mapped to stable API codes:

| Variant | API code | Notes |
| --- | --- | --- |
| `Dns` / `TcpConnect` | `ssh_network_error` | Includes host/port, no secrets |
| `Timeout` | `ssh_timeout` | Connect/auth/keepalive distinction in details |
| `HostKeyUnknown` | `host_key_unknown` | Pending user decision |
| `HostKeyRejected` | `host_key_rejected` | User declined |
| `HostKeyMismatch` | `host_key_mismatch` | Includes old/new fingerprint metadata |
| `AuthFailed` | `ssh_auth_failed` | No credential content |
| `PassphraseInvalid` | `key_passphrase_invalid` | Key metadata only |
| `UnsupportedAlgorithm` | `ssh_unsupported_algorithm` | Server/cipher/key details |
| `Protocol` | `ssh_protocol_error` | Parse/handshake failure |
| `Cancelled` | `operation_cancelled` | Caller cancellation |
| `ChannelClosed` | `ssh_channel_closed` | Remote close |
| `AgentUnavailable` | `ssh_agent_unavailable` | Agent socket/identity issue |
| `BackendUnavailable` | `ssh_backend_unavailable` | OpenSSH backend not configured |

Errors never include private key bytes, passphrases, or raw passwords.

## 10. Backend Abstraction and OpenSSH Backend

- russh is the initial backend (G1). Its types remain inside `messh-ssh`.
- An OpenSSH backend interface is reserved from G1 and evaluated in G7 for advanced compatibility
  (ProxyCommand, enterprise auth, hardware-backed keys, certificates, multiplexing). It runs the
  system `ssh` process in structured mode without shell interpolation of user input, behind the same
  `SshBackend` trait.
- Selecting a backend is explicit per profile or global setting; capability discovery advertises
  what each backend supports. Unsupported features produce clear errors rather than silent
  degradation.
- No backend receives raw vault keys through logs; OpenSSH backend uses a restricted temporary key
  file or agent forwarding boundary with 0600 permissions and immediate cleanup only when necessary
  and explicitly selected (documented security tradeoff).

## 11. Advanced Capabilities (G7+)

- Jump hosts / ProxyJump: chain connections through a jump session; each hop performs host
  verification and authentication independently. Hop keys are not exposed to the target.
- Local forwarding (`-L`), remote forwarding (`-R`), dynamic SOCKS (`-D`) via `russh` channel
  forwarding; bind defaults to loopback (`127.0.0.1`/`::1`) and non-loopback binding requires
  explicit confirmation.
- Certificates, hardware keys (SK keys via agent/backend support), connection multiplexing evaluated
  with concrete backend capabilities.
- SSH agent forwarding remains off by default and requires explicit per-host opt-in with warning.
- `ProxyCommand` only through the explicitly trusted OpenSSH backend, never via shell string
  interpolation; arguments parsed safely.

## 12. Testing Fixtures

- Integration tests use local OpenSSH server fixtures (containers or local sshd on a loopback port)
  with generated temporary host keys and test client keys. No public SSH servers and no real user
  credentials.
- Scenarios required by [../development/testing.md](../development/testing.md): success/failure auth,
  encrypted keys, unknown/changed host fingerprints, cancellation, network interruption, large
  output, concurrent sessions, slow consumers, SFTP operations and interruptions.
