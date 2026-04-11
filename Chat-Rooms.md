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
