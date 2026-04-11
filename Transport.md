# Transport

The SDK doesn't fetch cross-origin resources directly because browser extensions, userscripts, and plain pages all handle CORS differently. Instead, the consumer registers a fetch function once at startup, and SDK features that need cross-origin access (like [`ui.download.fromUrl`](Ui-Download)) call through it.

```js
import { transport } from 'ftl-ext-sdk';

// Browser extension — proxy through the background service worker
transport.register(async (url) => {
  const response = await chrome.runtime.sendMessage({
    type: 'ftl-sdk-fetch',
    url,
  });
  if (!response?.ok) throw new Error(response?.error || 'Fetch failed');
  return new Uint8Array(response.data);
});

// Userscript — use GM_xmlhttpRequest
transport.register((url) => new Promise((resolve, reject) => {
  GM_xmlhttpRequest({
    method: 'GET',
    url,
    responseType: 'arraybuffer',
    onload: (res) => resolve(new Uint8Array(res.response)),
    onerror: reject,
  });
}));

// Plain page — use fetch (only works if the target sends CORS headers)
transport.register(async (url) => {
  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return new Uint8Array(await res.arrayBuffer());
});

// Manual fetch
const bytes = await transport.fetchBytes('https://cdn.fishtank.live/...');

// Status checks
transport.isRegistered();   // boolean
transport.reset();          // clear (mainly for tests)
```

The registered function must return a `Promise<Uint8Array>`. The SDK validates this and throws if it gets anything else.

## Background service worker (extensions only)

If you're building an extension and using the message protocol shown above, your background service worker needs a matching handler:

```js
// background.js
chrome.runtime.onMessage.addListener((msg, sender, sendResponse) => {
  if (msg?.type !== 'ftl-sdk-fetch') return;

  (async () => {
    try {
      const response = await fetch(msg.url);
      if (!response.ok) {
        sendResponse({ ok: false, error: `HTTP ${response.status}` });
        return;
      }
      const buffer = await response.arrayBuffer();
      sendResponse({ ok: true, data: Array.from(new Uint8Array(buffer)) });
    } catch (err) {
      sendResponse({ ok: false, error: err.message });
    }
  })();

  return true; // keep the channel open for async sendResponse
});
```

And register it in your `manifest.json` with the relevant `host_permissions`:

```json
{
  "host_permissions": ["https://cdn.fishtank.live/*"],
  "background": {
    "service_worker": "background.js"
  }
}
```

The background worker runs with the extension's host permissions, not the page's origin, so it can fetch cross-origin URLs without CORS applying.
