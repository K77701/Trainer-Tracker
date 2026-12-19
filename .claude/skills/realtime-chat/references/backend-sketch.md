# Backend sketch: FastAPI WebSocket + Redis fan-out

A skeleton to adapt, not a drop-in. Uses `redis.asyncio` (redis-py) and the structure from fastapi-backend.

## Connection registry (one per worker process)

```python
# app/features/chat/realtime.py
import asyncio, json
from collections import defaultdict
from fastapi import WebSocket
from redis.asyncio import Redis

class ConnectionRegistry:
    def __init__(self, redis: Redis):
        self.redis = redis
        self.sockets: dict[str, set[WebSocket]] = defaultdict(set)   # user_id -> sockets on THIS worker
        self.pubsub = redis.pubsub()
        self._listener: asyncio.Task | None = None

    async def start(self) -> None:
        await self.pubsub.subscribe("chat:noop")          # keeps the listener alive with zero users
        self._listener = asyncio.create_task(self._listen())

    async def stop(self) -> None:
        if self._listener: self._listener.cancel()
        await self.pubsub.aclose()

    async def add(self, user_id: str, ws: WebSocket) -> None:
        if not self.sockets[user_id]:
            await self.pubsub.subscribe(f"chat:user:{user_id}")
        self.sockets[user_id].add(ws)

    async def remove(self, user_id: str, ws: WebSocket) -> None:
        self.sockets[user_id].discard(ws)
        if not self.sockets[user_id]:
            del self.sockets[user_id]
            await self.pubsub.unsubscribe(f"chat:user:{user_id}")

    async def _listen(self) -> None:
        async for msg in self.pubsub.listen():
            if msg["type"] != "message":
                continue
            user_id = msg["channel"].decode().removeprefix("chat:user:")
            for ws in list(self.sockets.get(user_id, ())):
                try:
                    await asyncio.wait_for(ws.send_text(msg["data"].decode()), timeout=5)
                except Exception:
                    await self.remove(user_id, ws)   # slow or dead client: it will reconnect and sync

async def publish_to_users(redis: Redis, user_ids: list[str], event: dict) -> None:
    payload = json.dumps(event, default=str)
    async with redis.pipeline(transaction=False) as pipe:
        for uid in user_ids:
            pipe.publish(f"chat:user:{uid}", payload)
        await pipe.execute()
```

Create the registry in `lifespan` (`app.state.registry`), call `start()`/`stop()` there.

## WebSocket endpoint

```python
from fastapi import APIRouter, WebSocket, WebSocketDisconnect, status

router = APIRouter()

@router.websocket("/ws")
async def chat_socket(ws: WebSocket):
    user = await authenticate_ws(ws)      # Authorization header (mobile) or ?ticket= (web, single-use, 60 s)
    if user is None:
        await ws.close(code=status.WS_1008_POLICY_VIOLATION)
        return
    await ws.accept()
    registry = ws.app.state.registry
    await registry.add(str(user.id), ws)
    try:
        while True:
            # client -> server: only light events (typing, ping). Messages are sent via REST.
            data = await asyncio.wait_for(ws.receive_json(), timeout=60)
            await handle_client_event(user, data)   # validates type, checks membership, throttles typing
    except (WebSocketDisconnect, asyncio.TimeoutError):
        pass
    finally:
        await registry.remove(str(user.id), ws)
```

Also close the socket when the access token's `exp` passes (schedule a task at connect time).

## Sending a message (service)

```python
async def send_message(session, redis, user, conversation_id, data: MessageCreate) -> MessageRead:
    async with session.begin():
        member = await repo.get_active_member(session, conversation_id, user.id)
        if member is None:
            raise NotFound("Conversation not found", "conversation_not_found")

        existing = await repo.get_by_client_id(session, user.id, data.client_message_id)
        if existing:
            return MessageRead.model_validate(existing)        # idempotent retry

        seq = await repo.next_seq(session, conversation_id)    # UPDATE ... SET last_seq = last_seq + 1 RETURNING last_seq
        msg = await repo.insert_message(session, conversation_id, seq, user.id, data)
        recipients = await repo.active_member_ids(session, conversation_id)
    # committed: now publish and queue push (outside the transaction)
    read = MessageRead.model_validate(msg)
    await publish_to_users(redis, [str(r) for r in recipients], {"type": "message.new", "v": 1, "data": read.model_dump(mode="json")})
    await enqueue_push(conversation_id, msg.id)               # worker sends FCM to offline, unmuted members
    return read
```

If two requests race on the same `client_message_id`, the UNIQUE constraint fails for one; catch `IntegrityError` and return the stored message.

## Nginx for WebSockets

```nginx
location /ws {
    proxy_pass http://api_upstream;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 75s;     # longer than the heartbeat interval
}
```
