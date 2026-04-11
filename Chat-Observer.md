# Chat Observer

The simplest way to watch chat. No auth, no extra connections. Observes the chat DOM for new messages and parses them.

```js
import { chat } from 'ftl-ext-sdk';

// Watch for new messages in the DOM
chat.observer.onMessage((msg) => {
  console.log(`${msg.username}: ${msg.message}`);

  // The raw DOM element is available for visual modifications
  if (msg.role === 'staff') {
    msg.element.style.backgroundColor = 'rgba(255, 0, 0, 0.1)';
  }
});

// Start observing (call after site is ready)
chat.observer.startObserving();

// Or wait for chat to appear, then start
await chat.observer.waitAndObserve();

// Convenience helpers
chat.observer.isStaffMessage(msg);
chat.observer.isFishMessage(msg);
chat.observer.isModMessage(msg);
chat.observer.isTTSMessage(msg);
chat.observer.isSFXMessage(msg);
chat.observer.isChatMessage(msg);
chat.observer.mentionsUser(msg, 'username');

// Stop observing
chat.observer.stopObserving();
```

> **Reliability warning:** The site uses react-window to virtualise chat, keeping only ~17 messages in the DOM at any time. React-window frequently replaces DOM nodes during re-renders, which can cause the observer to lose its connection. For reliable, long-running message capture, use [`chat.messages`](Chat-Messages) (Socket.IO) instead. The DOM observer is best suited for UI modifications where you need access to the rendered elements.

## Observer vs Socket — Which to use?

| | `chat.observer` (DOM) | `chat.messages` (Socket.IO) |
|---|---|---|
| Auth required | No | Optional |
| Extra connections | None | 1 WebSocket |
| Data | Text, username, avatar, level | Full normalised data + raw socket data |
| Reliability | May miss messages during re-renders | Captures every message |
| DOM access | Yes (element ref) | No (data only) |
| TTS/SFX | Only if rendered in chat | Dedicated events with deduplication |
| **Best for** | UI modifications, visual tweaks | Logging, analytics, bots |
