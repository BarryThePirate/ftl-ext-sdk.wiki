# Dom

Stable element selectors and DOM observation helpers.

```js
import { dom } from 'ftl-ext-sdk';

// Stable element access
dom.byId('chat-input');
dom.getChatContainer();
dom.getChatScrollContainer();
dom.getVideoElement();
dom.getVisibleChatMessages();

// Wait for elements
const el = await dom.waitForElement('#modal');

// Observe an element (returns disconnect function)
const disconnect = dom.observe(someElement, (mutations) => {
    // ...
}, { childList: true, subtree: true });

// Inject content (tagged with data-ftl-sdk for cleanup)
dom.inject(myElement, targetElement, 'append', 'my-injection');
dom.removeInjected('my-injection');  // remove specific
dom.removeInjected();                // remove all SDK injections
```

## getVideoElement()

Returns the currently focused player's `<video>`, or `null`.

- **Live (HLS)**: the video inside `#live-stream-player`.
- **VOD / archive**: the site gives its VOD player no stable id — it
  promotes the clicked tile's `<video>` into a fixed-position wrapper.
  When no live player exists, the first `<video>` with a `.fixed`
  ancestor is returned (grid tile videos sit in static wrappers, so
  this uniquely identifies the promoted player).
- Videos owned by extension UIs (anything under a `[data-ftl-sdk]`
  element) are never returned.
