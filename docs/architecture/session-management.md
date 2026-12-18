# Session Management

## 1. Purpose

The session manager owns SSH connection lifecycles and terminal I/O independently of frontends. It
is the authoritative component for session state, attachment, input ownership, output retention,
resize arbitration, cancellation, and cleanup.

## 2. State Machine

```text
Created → Connecting → VerifyingHost → Authenticating → Connected
                                                    ↘ Failed
Connected → Detaching → Detached
Detached → Connecting? (no: new connection = new session)
Detached/Connected → Disconnecting → Disconnected
Connected → Reconnecting (only when transport reconnect policy exists; never restores shell) → Connected/Failed
Connected/Connecting/VerifyingHost/Authenticating → Terminated (explicit cancel/terminate)
Any non-terminal state → Failed
```

| State | Meaning | Allowed next states |
| --- | --- | --- |
| `Created` | Session record allocated, nothing started | `Connecting`, `Terminated`, `Failed` |
| `Connecting` | Establishing TCP/transport | `VerifyingHost`, `Failed`, `Terminated` |
| `VerifyingHost` | Checking host key against known hosts/policy | `Authenticating`, `Failed`, `Terminated` |
| `Authenticating` | Running configured auth methods | `Connected`, `Failed`, `Terminated` |
| `Connected` | Channel/PTY active, I/O flowing | `Detaching`, `Disconnecting`, `Reconnecting`, `Failed` |
| `Detaching` | Flushing state before losing last attachment | `Detached`, `Connected` |
| `Detached` | Session active with zero attachments; output buffered bounded | `Connected` (new attach; state becomes Connected), `Disconnecting`, `Failed` |
| `Reconnecting` | Reserved for explicit transport reconnect attempts (new SSH connection/channel; documented as new shell only where supported) | `Connected`, `Failed`, `Terminated` |
| `Disconnecting` | Closing channels/SFTP, sending graceful disconnect | `Disconnected`, `Failed` |
| `Disconnected` | Transport closed cleanly | terminal |
| `Terminated` | Explicitly cancelled/terminated by user/daemon | terminal |
| `Failed` | Error occurred, with typed error attached | terminal |

Rules:

- Every transition emits `session.state_changed` with timestamp, previous state, new state, and
  redacted reason/error code.
- Terminal states cannot transition further.
- Attaching to a `Detached` session returns it to `Connected` (attachment active, transport already
  active) and emits the transition.
- `Detaching` is entered when the last attachment disconnects or detaches, then transitions to
  `Detached` after cleanup of per-attachment state (microseconds; no transport shutdown).
- Explicit `terminate` from any non-terminal state cancels pending connect/auth work and closes
  resources.

## 3. Session Record

Ephemeral in-memory fields:

- `session_id`: UUIDv7 assigned at creation.
- `created_at`, `state_changed_at`, state, terminal error.
- Host snapshot metadata (host id, display name, hostname, port, username, identity id) sufficient
  for display after host edits; no secrets retained.
- Kind: `shell` or `exec` (exec sessions stream output and exit status, then terminate).
- PTY dimensions (`cols`, `rows`) and terminal type.
- Attachments list: client id, attachment id, connected time, cursor sequence, input ownership.
- Output ring buffer and chunk sequence index.
- SSH connection handle, shell channel, SFTP handles (if any), cancellation token.
- Audit correlation id when created under an extension/nxa capability.

Sessions are not persisted across daemon restarts. Only recent-connection metadata may be recorded
in SQLite.

## 4. Output Buffering and Ordering

- The SSH reader assigns each received data chunk a monotonically increasing `seq: u64` starting at
  1 (per session) and an offset within the logical byte stream for diagnostics.
- Chunks are appended in receive order to a bounded ring buffer. Default capacity: **4 MiB** per
  session, configurable (`[terminal] session_buffer_bytes`, bounds e.g. 256 KiB–64 MiB).
- Ring buffer overwrites oldest bytes when full. It never grows without bound.
- Each chunk stores `seq`, byte length, and data. The buffer tracks `first_seq` (earliest retained)
  and `last_seq`.
- Attachments track their own `cursor` (next `seq` to deliver). Delivery is ordered by `seq`.
- When an attachment's cursor falls behind `first_seq` (gap), the server sends a JSON control frame
  `{"type":"gap","from_seq":<cursor>,"to_seq":<first_seq>,"reason":"buffer_overflow"}` and moves the
  cursor to `first_seq`. The session continues; the client displays a truncation notice.
- Output is never persisted to disk by default. Terminal recording is disabled by default and is
  not synchronized.

## 5. Backpressure

Three layers:

1. **SSH channel window:** russh flow control naturally applies backpressure to the remote server.
   The reader pauses reading when the downstream pipeline is saturated rather than dropping data.
2. **Session ring buffer:** fixed capacity; overwrite policy bounds memory; slow consumers receive a
   gap notification instead of unbounded replay queues.
3. **Per-attachment flow control:** credit-based window. Each attachment starts with **2 MiB** of
   send credit (configurable, bounded 64 KiB–16 MiB). The server sends output chunks only while the
   attachment has credit. The client consumes data and sends ACK frames (see
   [../specifications/terminal-stream.md](../specifications/terminal-stream.md)); the server
   restores credit up to the window.
4. **Per-attachment send queue:** bounded at one chunk or window size; the server pops chunks from
   the ring only when credit allows. There is no unbounded per-client queue.
5. **Output/session backpressure policy when ring is full and all consumers are stalled:** input is
   shown as delayed when writing to the SSH channel stalls; no memory growth. Sessions are never
   killed merely for backpressure, but an unresponsive client attachment may be closed if its
   WebSocket cannot drain control frames within a timeout (default 30 seconds).

## 6. Attachment and Detachment

- `POST /api/v1/sessions/{id}/attach` creates an attachment and returns attachment id plus buffer
  metadata (`first_seq`, `last_seq`, current dimensions, input owner). The actual stream is opened
  at `WS /api/v1/sessions/{id}/terminal?attachment_id=...&after_seq=<n>`.
- An attachment may specify `after_seq`:
  - `0` or omitted means start at the earliest retained chunk (`first_seq`).
  - A value within `[first_seq, last_seq+1]` replays from that cursor.
  - A value older than `first_seq` triggers immediate `gap` notification.
- Multiple attachments to one session are allowed. All authorized local clients for the same user
  may attach (authorization enforced at the API layer).
- Detach (`POST .../detach`) or WebSocket closure removes the attachment after flushing pending
  control messages. If it was the last attachment, session state becomes `Detached`; the SSH
  connection and PTY stay alive. Output continues to be consumed from SSH into the ring buffer.
- A detached session has no input owner. When the first client attaches to a `Detached` session it
  becomes input owner by default (configurable per attach request). Ownership changes emit
  `session.input_owner_changed`.
- `POST /api/v1/sessions/{id}/terminate` explicitly ends the session from any state.

## 7. Input Ownership and Arbitration

- Exactly one attachment may own input at a time. Only input frames from the owner are written to
  the SSH channel; frames from others are dropped and generate a control error
  `{"type":"error","code":"not_input_owner"}` (rate-limited).
- Session creator receives input ownership if it attaches; otherwise the first attachment claims it
  by default unless it requests observer-only.
- Ownership transfer:
  - The current owner may release ownership (`POST .../input-owner` with `{"action":"release"}`).
  - Any authorized client may request takeover (`{"action":"takeover"}`). Because local clients
    authenticate as the same user, takeover is permitted but emits an event and an audit entry;
    the previous owner is notified. Optional confirmation for takeover can be configured.
  - If the owner detaches/crashes, ownership is released after a short grace period (default 5
    seconds) or immediately if another client requests it.
- Input is forwarded in arrival order from the owner only. There is no interleaving of multiple
  clients' keystrokes.
- Input bytes are never replayed after a WebSocket reconnect or session reconnect. A client must not
  automatically resend unacknowledged input; the terminal stream has no input replay buffer.
- Paste operations are ordinary input; bracketed paste sequences are passed through only if enabled
  for the session and terminal.

## 8. Resize Arbitration

- The input owner controls PTY size. `resize` frames from non-owners are rejected with
  `not_input_owner`.
- When ownership transfers, the new owner may send initial dimensions; the session applies them and
  updates metadata. If no resize arrives, dimensions remain unchanged.
- Detached sessions keep their last dimensions.
- Dimensions are validated (for example `cols` 1–1000, `rows` 1–500); out-of-range values are
  rejected and do not reach the SSH channel.
- Resize events are emitted to all attachments so frontends can match rendering dimensions.

## 9. Failure Cases

| Event | Behavior |
| --- | --- |
| Frontend crashes | Socket closes; attachment removed; ownership released; session continues; if last attachment, state `Detached` |
| Frontend disconnects network | Same as crash after heartbeat timeout; bounded buffers; no input replay |
| Multiple frontends attach | All receive output per cursor/credits; single input owner; ownership events |
| Remote server disconnects | Reader gets EOF/error; session transitions `Disconnecting` → `Disconnected` or `Failed`; attachments notified; no automatic reconnect loop |
| Daemon restarts | Sessions do not survive; clients reconnect to new daemon, show placeholders/reconnect actions; layout unaffected |
| Network becomes unavailable | Connect/auth attempts fail with typed network error and cancellation support; active sessions fail on keepalive timeout |
| Slow output consumer | Credit window stops delivery; ring may overwrite; client receives gap; no unbounded memory |
| User changes terminal dimensions | Owner resize validated, applied to PTY, broadcast to attachments |
| SFTP transfer active when session terminates | Transfer cancelled, partial local file handling per SFTP rules; handles closed |
| Vault locks while connected | Existing sessions continue; new connections and key operations require unlock |

## 10. Keepalive and Timeouts

- Connect timeout default 15 seconds (configurable).
- Keepalive interval default 30 seconds with 3 missed responses before failure (configurable);
  keepalive uses SSH global requests or protocol-level keepalive without injecting terminal data.
- Auth keyboard-interactive prompts have a bounded response timeout; cancellation closes the
  attempt.
- Termination cleanup has a bounded timeout (3–5 seconds); lingering tasks are aborted and logged
  without secrets.

## 11. Resource Limits

- Maximum concurrent sessions: configurable, default 64 (bounded, e.g. 1–512). Creation beyond the
  limit returns `session_limit_reached`.
- Each session: ring buffer capacity plus channel/attachment metadata.
- Maximum attachments per session: configurable, default 8.
- No unbounded event subscribers or WebSocket connections: server enforces connection limits and
  per-connection buffered message limits.

## 12. Cleanup Invariants

On termination, failure, or daemon shutdown:

1. Cancel connect/auth/keepalive tasks.
2. Close SFTP handles and cancel transfers owned by the session.
3. Close shell channel and send SSH disconnect where possible.
4. Remove attachment registrations and wake blocked senders.
5. Drop and zeroize session secrets (if any) and free ring buffer memory.
6. Emit final event and mark the session terminal state.

Cleanup is idempotent and must succeed even if the transport has already failed.
