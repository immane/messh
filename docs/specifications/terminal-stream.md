# Terminal Stream Protocol Specification (v1)

## 1. Endpoint

```text
WS /api/v1/sessions/{session_id}/terminal?attachment_id=<id>&after_seq=<u64>
```

- Authentication: same as API (bearer over local IPC or session cookie/origin validation over
  loopback). The attachment must have been created via `POST /api/v1/sessions/{id}/attach` by the
  authenticated client; `attachment_id` alone is not an authorization token.
- HTTP Upgrade must include valid Origin/Host for browser sessions.
- Subprotocol: none required; frames are WebSocket text (JSON control) and binary (data/input).
- No query-string tokens/passwords.

## 2. Frame Types

### 2.1 Text Frames (JSON Control, server ↔ client)

Server → client:

```json
{ "type": "attached", "session_id": "...", "attachment_id": "...", "input_owner": true,
  "cols": 120, "rows": 32, "first_seq": 1, "last_seq": 1234, "cursor": 1,
  "credit_bytes": 2097152 }
```

```json
{ "type": "gap", "from_seq": 10, "to_seq": 500, "reason": "buffer_overflow" }
```

```json
{ "type": "resized", "cols": 120, "rows": 32 }
```

```json
{ "type": "input_owner_changed", "input_owner": false, "attachment_id": "..." }
```

```json
{ "type": "error", "code": "not_input_owner", "message": "..." }
```

```json
{ "type": "truncated", "reason": "protocol_error" }
```

Client → server:

```json
{ "type": "ack", "bytes": 65536 }
```

(AC acknowledgement is also available as binary frame type `0x04`; clients should use one form
consistently. JSON control is optional convenience; server accepts both.)

### 2.2 Binary Frames (Data/Input/Resize/Ack)

All binary frames start with a 1-byte `kind`; multi-byte integers are big-endian. Max frame payload
is 64 KiB (default; configurable within bounds). Malformed frames close the socket with protocol
error.

| Kind | Direction | Layout | Meaning |
| --- | --- | --- | --- |
| `0x01` | server → client | `kind:u8`, `seq:u64`, `data:[u8]` | Terminal output chunk with session chunk sequence |
| `0x02` | client → server | `kind:u8`, `data:[u8]` | Terminal input bytes (validated for input owner) |
| `0x03` | client → server | `kind:u8`, `cols:u16`, `rows:u16` | Resize request (input owner only) |
| `0x04` | client → server | `kind:u8`, `bytes:u32` | Flow-control acknowledgement: number of output bytes consumed |

Frames with unknown kinds are rejected (`protocol_error`) and the connection is closed. Length
validation: `0x01` requires at least 9 bytes; `0x03` exactly 5 bytes; `0x04` exactly 5 bytes;
`0x02` payload length 0 is allowed (no-op) but counted against rate limits.

## 3. Output Delivery and Flow Control

- Output chunks carry a per-session monotonically increasing `seq: u64` assigned by the session
  manager (starts at 1). Chunk boundaries are server-defined; clients must treat data as a byte
  stream and not assume chunk sizes.
- On attach, server computes `first_seq`/`last_seq` and the client's starting cursor:
  - `after_seq` omitted/0 → earliest retained chunk (`first_seq`);
  - `after_seq` within retained range → next chunk with `seq > after_seq` (attach response includes
    `cursor`);
  - `after_seq < first_seq - 1` → send `gap` with `from_seq = first_seq`, `to_seq = first_seq` and
    start at `first_seq` (or report the actual retained range).
- Credit window: server tracks `outstanding_bytes` sent but not acknowledged per attachment,
  initially `credit_bytes` (default 2 MiB). Server sends `0x01` frames only while
  `outstanding_bytes < credit_bytes`; it may split chunks to respect remaining credit.
- Client acknowledges consumed bytes with `0x04` (`bytes` = number of output payload bytes consumed
  by the terminal/application queue; control/header bytes are not counted). Server subtracts from
  `outstanding_bytes`, capped at the window size; over-acknowledging clamps and is rate-limited.
- If the ring buffer overwrites chunks not yet sent (cursor < `first_seq`), the server sends a
  `gap` control frame with the missing range and resumes at `first_seq`. No silent corruption.
- When all attachments are slow/stalled, the session ring overwrites oldest data and SSH
  backpressure via channel windows limits remote output; the SSH session is not disconnected solely
  for backpressure. An attachment that does not drain its WebSocket (queue full or no pong within
  timeout) is closed after a bounded timeout (default 30 seconds).
- Per-connection send queue is bounded (one chunk/window); the server does not allocate unbounded
  per-client buffers.

## 4. Input Delivery

- Client sends `0x02` frames; the server checks that the attachment is the current input owner and
  the session is `Connected`.
- Non-owner input: rejected with control `error` code `not_input_owner` (rate-limited) and dropped;
  never forwarded.
- Input is written to the SSH channel in the order received from the owner. There is no input
  sequence number, acknowledgement, or replay buffer. Clients must not retry input after reconnect
  automatically.
- Input frame size ≤ 64 KiB default; bursts are rate-limited per connection; excess is rejected or
  connection closed on abuse.
- Bracketed paste and newlines are forwarded as bytes; the server does not modify input. Snippet
  execution uses the same input path or exec API as appropriate.
- Input is allowed only when session state is `Connected`; otherwise control error
  `session_not_connected`.

## 5. Resize

- Input owner sends `0x03` with `cols` and `rows`; validation bounds `cols` 1–1000, `rows` 1–500.
- Invalid values produce control `error` code `invalid_dimensions` and are ignored.
- Non-owner resize produces `not_input_owner`.
- Accepted resize updates session metadata, applies SSH window-change, and broadcasts `resized` to
  all attachments (and `session.resized` event).
- On ownership transfer, new owner may send resize; previous dimensions persist until then.

## 6. Connection Lifecycle

1. Client creates attachment via REST, then opens WS. If attachment missing/expired/another client
   already bound to it, server closes with `4401`/`4403`/`1008`.
2. Server sends `attached` control with buffer range, dimensions, ownership, and credit.
3. Server begins output replay/delivery respecting `after_seq` and credits.
4. Client sends input/resize when owner; acknowledges output.
5. On WS close/detach, server removes attachment, releases/transfers ownership per session policy.
   If last attachment disconnects, session becomes `Detached`; transport stays alive.
6. Session termination/failure sends final control state/close (code `1000` for normal termination,
   `1011`/`4404` style for failure), then closes WS. Clients reconcile state via REST/events.

## 7. WebSocket Close Codes

| Code | Meaning |
| --- | --- |
| `1000` | Normal close (detach/termination) |
| `1008` | Policy violation (auth/ownership/protocol abuse) |
| `1011` | Internal/server error |
| `1013` | Slow consumer/overload |
| `4401` | Unauthenticated/expired authentication |
| `4403` | Forbidden/attachment mismatch |
| `4404` | Session/attachment not found |
| `4426` | Protocol version/frame invalid |

## 8. Security Rules

- No terminal output is logged by default; debug stream capture is explicit opt-in and redaction/
  size limits apply.
- Output bytes are untrusted; clients apply terminal escape restrictions (see
  [../architecture/terminal-engine.md](../architecture/terminal-engine.md) and
  [../security/threat-model.md](../security/threat-model.md)).
- Session/attachment authorization is enforced on attach and WS upgrade; revalidated on input
  ownership changes and authorization revocation. Revoked clients are disconnected.
- Terminal stream sockets never carry API JSON secrets/credentials; keyboard-interactive prompts
  go through the prompt API/events, not terminal bytes.

## 9. Client Implementation Guidance

- Web frontend: WebSocket binaryType `arraybuffer`; write output to xterm.js; send ACK based on
  bytes written/queued; disable automatic input retry; reconnect by creating a fresh attachment and
  using `after_seq` from the last rendered chunk (if within retention) to minimize gaps, displaying
  a notice when a gap is reported.
- TUI: same protocol over local IPC WebSocket; render emulator state in Ratatui; process control
  messages on the UI loop without blocking input.
- Reference implementation and tests must verify bounding, gap handling, ownership rejection, and
  malformed frame handling.

## 10. Test Scenarios

- Attach with omitted/0/valid/too-old `after_seq`; attach while detached and connected.
- Ownership transfer/takeover; non-owner input/resize rejection; owner detach releasing ownership.
- Credit exhaustion stops output; ACK resumes; over-ack clamped; slow client disconnect timeout.
- Ring buffer overflow produces `gap` and resumes; memory stays bounded under large output.
- Multiple attachments with independent cursors; one slow client does not stall another.
- Resize validation and broadcast; resize on detached session behavior.
- Input burst limits; malformed/short/oversized frames; unknown kinds; invalid UTF-8 control JSON.
- Session termination/failure closes sockets with documented codes; client reconnect never replays
  input.
