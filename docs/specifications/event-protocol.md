# Event Protocol Specification (v1)

## 1. Transport and Connection

- Endpoint: `WS /api/v1/events` over the same authenticated transport as the API (local IPC or
  loopback loop with session cookie/bearer). Origin/Host validation applies.
- Messages are UTF-8 JSON text frames. Binary frames are rejected on the event socket (terminal
  and exec streams use separate sockets).
- Max inbound message size 64 KiB; max subscriptions per connection bounded (default 64).

## 2. Handshake

On connect, the server sends:

```json
{
  "type": "hello",
  "protocol_version": 1,
  "server_time": "2026-01-01T00:00:00.000Z",
  "heartbeat_interval_ms": 20000
}
```

The client may send a subscription message immediately (or use query `?subscribe=...` at upgrade
for simple clients):

```json
{
  "type": "subscribe",
  "id": "sub-1",
  "topics": ["session.*", "transfer.*", "sync.*", "vault.*"],
  "after_seq": 0
}
```

Server acknowledges:

```json
{ "type": "subscribed", "id": "sub-1", "topics": ["session.*"], "replay": "available|resync_required" }
```

Subscriptions without `after_seq` start at current head. With `after_seq`, the server replays
retained events with `seq > after_seq` if available; otherwise responds `resync_required` and the
client must refresh state via REST endpoints.

Client messages: `subscribe`, `unsubscribe` (`{ "type": "unsubscribe", "id": "sub-1" }`), `ping`.
Server sends `pong` on ping and periodic heartbeat pings; missed pongs/broken socket closes the
connection.

## 3. Event Envelope

```json
{
  "type": "event",
  "event": "session.state_changed",
  "seq": 123,
  "ts": "2026-01-01T00:00:00.000Z",
  "data": { "session_id": "...", "previous": "Connecting", "state": "Connected" }
}
```

- `seq`: monotonically increasing per daemon process (u64). Resets on daemon restart; clients
  detect restart via new `hello.server_instance_id`.
- Ordering: events are delivered in `seq` order per connection; gaps indicate dropped/skipped
  subscription filters, not reordering. Clients may detect missing seq and resync.
- Delivery is at-least-once within retention; clients should be idempotent by event identity
  (`event` + `seq` or resource revision).
- Event payloads never contain secrets, terminal byte streams, passwords, private keys, or tokens.
  Terminal output travels only on the terminal stream socket. Large outputs are referenced by
  identifiers and fetched via REST.

## 4. Replay Buffer and Backpressure

- The daemon keeps a bounded replay buffer (default 2,000 events or 5 minutes, configurable
  within bounds). Events outside retention are not replayable; clients receive `resync_required`.
- Each connection has a bounded outbound queue (default 256 events / 1 MiB serialized). If a client
  falls behind, the server disconnects it with close code `1013` (try again later); clients
  reconnect and reconcile via REST or `after_seq` if still retained. No unbounded buffering.
- Slow event consumers must never block core operations; events are emitted through non-blocking
  bounded channels/lagging broadcast where slow receivers are dropped.

## 5. Topics and Event Types

Topic patterns support exact names and trailing `*` (for example `session.*`). Unknown topics are
ignored (forward compatibility) or return `subscription_unknown_topic`; clients should tolerate
unknown event types.

| Event | Data (key fields) | Notes |
| --- | --- | --- |
| `session.created` | `session` metadata | |
| `session.state_changed` | `session_id`, `previous`, `state`, `reason_code?` | State machine transitions |
| `session.output_truncated` | `session_id`, `first_seq`, `last_seq` | Buffer overwrite/gap advisory (stream also sends gap control) |
| `session.input_owner_changed` | `session_id`, `attachment_id?` | Null means none |
| `session.resized` | `session_id`, `cols`, `rows` | |
| `session.attachment_connected` / `session.attachment_disconnected` | `session_id`, `attachment_id` | |
| `session.closed` | `session_id`, `state`, `error?` | Terminal states |
| `prompt.created` | `prompt_id`, `kind`, `session_id?`, `details` | Host key, keyboard-interactive; public details only |
| `prompt.resolved` | `prompt_id`, `outcome` | |
| `exec.started` / `exec.output_summary` / `exec.finished` | `exec_id`, status/exit code (no output bytes) | Output via exec stream |
| `transfer.created` / `transfer.progress` / `transfer.finished` | `transfer_id`, `bytes_transferred`, `total_bytes?`, status | Progress throttled/coalesced (for example max 10 Hz) |
| `vault.state_changed` | `state` (`locked`/`unlocked`/`uninitialized`/`corrupted`) | No secrets |
| `vault.rotation_progress` | `generation`, `completed`, `total` | |
| `sync.started` / `sync.progress` / `sync.finished` / `sync.error` | `provider_id`, `run_id`, phase, counters, error code | No object plaintext |
| `sync.conflict_created` / `sync.conflict_resolved` | `conflict_id`, `object_id`, `provider_id` | |
| `extension.state_changed` | `extension_id`, `status`, `error_code?` | |
| `extension.permission_changed` | `extension_id`, `grant_id`, `action` | |
| `approval.created` / `approval.resolved` | `approval_id`, `extension_id`, `capability`, `summary`, decision | Summary never includes secrets |
| `task.created` / `task.updated` / `task.finished` | `task_id`, `extension_id`, `status`, progress | |
| `audit.appended` | `audit_id`, `action`, `ts` (details fetched via API) | Optional subscription |
| `notification` | `level`, `title`, `message`, `code?` | User-facing non-secret notifications |
| `daemon.shutting_down` | `reason`, `deadline_ms` | Sent before shutdown where possible |
| `host_key.conflict` | `hostname`, `port`, fingerprints, `conflict_id` | Security-sensitive; no auto-resolution |

## 6. Ordering and Consistency Rules

- State-changing API responses and events may race; clients reconcile by fetching the resource or
  applying event payloads idempotently using revisions/states.
- Events that reference a revision include it where applicable; clients ignore stale revisions.
- `session.state_changed` events always include previous/new state and follow valid state machine
  transitions.
- Daemon restart creates a new `server_instance_id`; all sessions are gone, vault returns to locked
  (unless keychain unlock configured), extension processes restarted per policy. Clients clear
  live-session state and resubscribe.

## 7. Security

- Event socket requires the same authentication as API; unauthenticated upgrades rejected.
- No secrets in events; authorization scoping still applies (extension principals do not receive
  owner event socket; extension events go through their JSON-RPC channel with scope checks).
- Payload sizes bounded per event; server truncates/rejects oversized user-controlled strings
  (host names, notifications) to safe limits.
- Close codes: `1000` normal, `1008` policy/auth violation, `1011` internal error, `1013` slow
  consumer/overload, `4401` unauthenticated, `4403` forbidden, `4426` protocol version mismatch.

## 8. Testing Requirements

- Subscription filtering, replay within retention, `resync_required` after retention/restart.
- Slow consumer gets disconnected without affecting core or other clients; memory bounded.
- Event ordering and daemon restart instance id behavior.
- No secret leakage in any event payload (fixture scan).
- Malformed client messages produce predictable error/close without panics.
