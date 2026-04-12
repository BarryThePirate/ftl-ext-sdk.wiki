# Chat Rooms

By default, the primary socket receives Global chat only. Use `chat.rooms` to subscribe to Season Pass and Season Pass XL rooms. Messages from all subscribed rooms flow through the same [`chat.messages.onMessage()`](Chat-Messages) callbacks — each message includes a `chatRoom` field indicating its source.

Room subscriptions require authentication (the server silently ignores room switches from anonymous sockets). The SDK auto-detects the auth token from the site's cookie.

```js
import { chat } from 'ftl-ext-sdk';

// Subscribe to additional rooms
await chat.rooms.subscribe('Season Pass');
await chat.rooms.subscribe('Season Pass XL');

// Or subscribe to all extra rooms at once
await chat.rooms.subscribeAll();

// Messages now include chatRoom field
chat.messages.onMessage((msg) => {
  console.log(`[${msg.chatRoom}] ${msg.username}: ${msg.message}`);
});

// Check subscriptions
chat.rooms.getSubscribed();                // ['Season Pass', 'Season Pass XL']
chat.rooms.isSubscribed('Season Pass');    // true

// Unsubscribe
chat.rooms.unsubscribe('Season Pass XL');
chat.rooms.unsubscribeAll();
```

> **Note:** Each room subscription opens a separate authenticated WebSocket connection. Global is always handled by the primary socket and cannot be unsubscribed.

## Reconnect handling

Room sockets have **auto-reconnect disabled**. If a room socket disconnects (network blip, etc.), it stays disconnected — the SDK does NOT silently reconnect it. The consumer is responsible for re-establishing room subscriptions when appropriate.

This is intentional. The fishtank.live backend tracks "current chat room" per user account, not per socket. When an authenticated socket reconnects with a room subscription, the backend interprets that as the user switching to that room, and pushes a `chat:room` event to the site's own chat socket — which causes the site's chat UI to switch rooms unexpectedly. By disabling auto-reconnect, the SDK puts the consumer in control of when room sockets re-establish, so they can be sequenced after the site's own socket has settled.

### Recommended pattern for extensions

Listen for the primary socket's disconnect/connect events and re-establish rooms manually:

```js
import { socket, chat } from 'ftl-ext-sdk';

let monitoredRooms = ['Season Pass', 'Season Pass XL'];

await socket.connect(io, msgpackParser);
const raw = socket.getSocket();

raw.on('disconnect', () => {
  // Tear down all room sockets so they don't sit in a stale state
  chat.rooms.unsubscribeAll();
});

raw.on('connect', async () => {
  // Re-subscribe after reconnect. If you can detect the user's
  // currently selected room (e.g. via React store inspection),
  // you may also want to call the site's room change action
  // to recover from any backend state corruption.
  for (const room of monitoredRooms) {
    await chat.rooms.subscribe(room);
  }
});

// Initial subscription
for (const room of monitoredRooms) {
  await chat.rooms.subscribe(room);
}
```

The Fishtank Live Extended extension uses a more complete version of this pattern that also detects and corrects post-reconnect room corruption — see its `current/src/index.js` and `current/chat-filter.js` for reference.
