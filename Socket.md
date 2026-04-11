# Socket

Socket.IO connection to the fishtank.live WebSocket server.

```js
import { socket } from 'ftl-ext-sdk';
import { io } from 'socket.io-client';
import * as msgpackParser from 'socket.io-msgpack-parser';

// Connect (pass the socket.io-client and msgpack parser)
// token: null = unauthenticated, undefined = auto-detect from cookie
await socket.connect(io, msgpackParser, { token: null });

// Room constants
socket.ROOMS.GLOBAL;          // 'Global'
socket.ROOMS.SEASON_PASS;     // 'Season Pass'
socket.ROOMS.SEASON_PASS_XL;  // 'Season Pass XL'

// Listen for any raw event
const unsub = socket.on('chat:message', (data) => {
  console.log(data);
});

// Later: unsubscribe
unsub();

// Check connection status
socket.isConnected();      // true/false
socket.isAuthenticated();  // true/false

// Force a reconnect (e.g. after detecting stale connection)
socket.forceReconnect();

// Disconnect
socket.disconnect();

// Access the raw socket instance
socket.getSocket();
```

## Known Events

| Constant | Event Name | Description |
|----------|-----------|-------------|
| `EVENTS.CHAT_MESSAGE` | `chat:message` | Chat messages (including happenings) |
| `EVENTS.CHAT_ROOM` | `chat:room` | Room change events |
| `EVENTS.CHAT_PRESENCE` | `chat:presence` | Chat presence updates |
| `EVENTS.TTS_INSERT` | `tts:insert` | TTS submissions |
| `EVENTS.TTS_UPDATE` | `tts:update` | TTS status changes |
| `EVENTS.SFX_INSERT` | `sfx:insert` | SFX submissions |
| `EVENTS.SFX_UPDATE` | `sfx:update` | SFX status changes |
| `EVENTS.CRAFTING_RECIPE_LEARNED` | `items:crafting-recipe:learned` | New crafting recipe discovered |
| `EVENTS.NOTIFICATION_GLOBAL` | `notification:global` | Global notifications / admin messages |
| `EVENTS.PRESENCE` | `presence` | User presence updates |

> **Note:** The server sends TTS and SFX events inconsistently — sometimes `:insert`, sometimes `:update`, sometimes both. If you use [`chat.messages.onTTS()`](Chat-Messages) / [`chat.messages.onSFX()`](Chat-Messages) (recommended), the SDK listens on both and deduplicates automatically. If you use raw `socket.on()`, you'll need to handle this yourself.

See also: [Raw Socket Data](Raw-Socket-Data) for quirks of the raw event payloads.
