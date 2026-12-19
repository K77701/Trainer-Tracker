---
name: realtime-chat
description: Design and build in-app chat and real-time updates between users with FastAPI WebSockets, Redis and PostgreSQL on the backend and Flutter on the client - WebSocket authentication, membership checks on every message and subscription, multi-worker fan-out with Redis pub/sub, message persistence with per-conversation ordering, catching up on missed messages after reconnect or offline, no duplicates, read receipts and unread counts, typing/presence, attachments, history pagination, reconnect logic and push notifications with Firebase Cloud Messaging (FCM). Use this whenever the user wants chat, messaging, conversations, direct messages, group chat, live updates, notifications, WebSockets or "real-time" anything, even for a small feature like live status changes.
---

# Real-time chat

When you use this skill, first write one line: `Using skill: realtime-chat`.

Chat looks simple and fails in subtle ways: messages that reach the wrong person, arrive twice, arrive out of order, or vanish when the phone was offline. The rules below prevent those. Also apply api-security (auth and ownership), postgres-database (schema) and fastapi-backend (structure).

## Core design (use this unless the spec says otherwise)

1. **PostgreSQL is the source of truth.** A message exists once it is committed to the DB. Real-time delivery is a best-effort speed-up on top.
2. **Send over HTTP, receive over WebSocket.** `POST /api/v1/conversations/{id}/messages` is validated, authorized, rate-limited, idempotent and retryable like any endpoint. The WebSocket pushes events to clients. (Sending over the socket is allowed, but then it must apply exactly the same checks and acks.)
3. **Persist, then publish.** Commit the message, then publish an event to Redis. Never publish before commit (receivers could see a message that rolls back).
4. **Fan-out across workers with Redis pub/sub.** Each worker process holds its own sockets; a message must reach sockets on all workers. Publish to a per-user channel (`chat:user:{user_id}`) for every member; each worker subscribes to channels of users connected to it.
5. **Pub/sub can lose events** (worker restart, network blip). Clients therefore **sync from the DB** on every connect/reconnect and when the app returns to foreground. Real-time + sync = nothing lost.

## Data model

```
conversations(id, type: direct|group, title, created_by, last_seq bigint default 0, created_at, updated_at)
conversation_members(conversation_id FK, user_id FK, role: owner|admin|member, joined_at,
                     last_read_seq bigint default 0, muted_until, left_at,
                     PRIMARY KEY (conversation_id, user_id))
messages(id uuid, conversation_id FK, seq bigint, sender_id FK, client_message_id uuid,
         kind: text|image|file|system, body text, attachment_id FK null,
         created_at timestamptz, edited_at, deleted_at,
         UNIQUE (conversation_id, seq), UNIQUE (sender_id, client_message_id))
attachments(id, owner_id, storage_key, content_type, size_bytes, status, created_at)
device_tokens(id, user_id, token UNIQUE, platform, last_seen_at)
```

- **Ordering:** assign `seq` inside the insert transaction: `UPDATE conversations SET last_seq = last_seq + 1 WHERE id = :cid RETURNING last_seq`. This row lock serializes writers per conversation and gives a gap-free, strictly increasing order. Clients sort by `seq`, never by device clock.
- **No duplicates:** the client generates `client_message_id` (UUID) when the user taps send and reuses it on every retry. `UNIQUE (sender_id, client_message_id)` makes retries return the existing message instead of inserting a second one.
- Direct chats: enforce one conversation per pair (store a sorted `pair_key` with UNIQUE), so two people don't end up with two threads.
- Index `messages (conversation_id, seq DESC)` for history; index `conversation_members (user_id)` for the inbox.

## Authorization (the most important part)

- **WebSocket handshake:** authenticate before `await websocket.accept()`. Mobile clients send `Authorization: Bearer <access token>` as a handshake header. Browser clients can't set headers: issue a short-lived (30-60 s), single-use **ws ticket** from an authenticated REST endpoint and pass it as a query param. Never put long-lived tokens in URLs (they end up in logs). Reject with close code 1008.
- **Token expiry:** close the socket (code 4001 or 1008) when the access token expires, or require the client to send a fresh token message; the client then reconnects with a refreshed token.
- **Membership on every action:** check `conversation_members` (with `left_at IS NULL`) on send, on history read, on mark-as-read, on attachment download and when deciding who receives an event. Never trust a `conversation_id` from the client.
- When a member is removed or leaves, stop delivering immediately: they no longer receive fan-out (recipient list comes from the DB at publish time) and their cached membership is invalidated.
- Respect blocks: a blocked user can't create a direct chat with, or message, the blocker.
- Validate and limit: max body length (e.g. 4000 chars), rate limit per user (e.g. 20 msgs / 10 s), reject empty messages. Render message text as plain text in the app (no HTML/markdown injection); linkify safely.

## WebSocket connection handling

- One socket per app session, multiplexing all conversations. Events are JSON: `{"type": "message.new" | "message.updated" | "read" | "typing" | "presence", "data": {...}}`. Version the event schema.
- Heartbeat: server pings every ~25 s; drop the connection if no pong / no activity in ~60 s. Configure Nginx: `proxy_http_version 1.1`, `Upgrade`/`Connection` headers, `proxy_read_timeout` above the heartbeat interval.
- Each connection has a bounded outgoing queue; if a client is too slow, close it (it will reconnect and sync) instead of letting memory grow.
- Graceful shutdown: on deploy, close sockets with a "going away" code (1001) so clients reconnect to new workers.
- Don't hold a DB session open for the life of a socket; open short sessions per operation.

## Sync and missed messages

- Client stores, per conversation, the highest `seq` it has. On connect/reconnect/foreground: `GET /api/v1/conversations/sync?since=<last global cursor>` (conversations changed since) and `GET /conversations/{id}/messages?after_seq=<n>&limit=100` until caught up.
- Real-time events carry `seq`; if the client sees a gap (`got 15, had 12`), it fetches the missing range.
- History pagination: cursor by `seq` (`before_seq=<n>&limit=50`), newest first. Never offset pagination for chat.
- Edits and deletes are events too (`message.updated` with `edited_at`/`deleted_at`); deleted messages become tombstones ("This message was deleted"), not gaps.

## Read receipts, unread, typing, presence

- Mark as read: `POST /conversations/{id}/read {"seq": n}`; only move `last_read_seq` forward (`GREATEST`). Unread count = `last_seq - last_read_seq` (minus own messages if needed). Broadcast a `read` event to other members (respect a privacy setting if the spec has one).
- Typing and presence are **ephemeral**: never stored in PostgreSQL. Typing events throttled (max one per 3 s per user per conversation) and expire client-side after ~5 s. Presence in Redis with TTL refreshed by heartbeat.

## Attachments

- Upload flow: client asks `POST /attachments` (size, type) -> server validates and returns a presigned upload URL to object storage (S3-compatible) -> client uploads -> client sends message with `attachment_id`. The server checks the attachment belongs to the sender and finished uploading.
- Limits on size and allowed types; verify type by content on the server or a processing job; strip image metadata (EXIF location) if privacy matters; generate thumbnails in a background job.
- Downloads via short-lived signed URLs issued only after a membership check. Never public buckets.

## Push notifications (FCM)

- Use the FCM HTTP v1 API via the official `firebase-admin` SDK on the backend (the legacy FCM API is shut down). Service account JSON is a secret (env/secret store, not git).
- Register device tokens after login (`POST /devices`), refresh on token change, delete on logout and when FCM returns "unregistered/invalid".
- Send push from a background worker after commit, to members who are not currently connected (or always, and let the app suppress it in foreground) and not muted.
- Keep the payload minimal: conversation id, message id, sender name; consider hiding message text in the notification for sensitive apps. Tapping opens the conversation via a deep link (go_router), then the app syncs from the API.
- Collapse/thread notifications per conversation; set Android notification channel and iOS badge from unread count.

## Flutter client

- Use `web_socket_channel` (mobile: `IOWebSocketChannel.connect(uri, headers: {...})`) inside a repository/service, exposed through Riverpod (see flutter-app). Widgets never touch the socket.
- Reconnect with exponential backoff + jitter (1 s, 2 s, 4 s ... max 30 s); reset after a stable connection; refresh the access token before reconnecting if it's expired.
- Pause the socket when the app goes to background (mobile OSes kill it anyway) and rely on push; on resume, reconnect and sync.
- **Optimistic UI:** show the message immediately with status `sending`, keyed by `client_message_id`; replace with the server message on success; show `failed` with a retry button on error. Retry reuses the same `client_message_id`.
- Merge incoming events into a per-conversation list keyed by message id and ordered by `seq`; ignore duplicates.
- Optional local cache (Drift/SQLite) for offline reading and fast startup; the server remains the truth.
- Chat list virtualization (`ListView.builder` with `reverse: true`), load older pages when scrolled to the top, keep scroll position when new messages arrive while reading history.
- Arabic/RTL: message bubbles align by `Directionality`/sender, not hard-coded left/right; mixed Arabic/English text uses proper bidi (wrap user text in its own `Directionality` based on content if needed).

## Tests you must write (testing-quality)

- Non-member can't send, read history, mark read, download attachment, or receive events (403/404 and no delivery).
- Same `client_message_id` sent twice -> one message.
- Two concurrent sends -> distinct, consecutive `seq`.
- Reconnect after missing events -> sync returns exactly the missed messages.
- Removed member stops receiving immediately.
- WebSocket without/with expired token is rejected.

See `references/backend-sketch.md` for a FastAPI WebSocket + Redis fan-out skeleton.
