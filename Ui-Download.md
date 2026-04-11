# Ui Download

Trigger real file downloads in the user's browser. Uses an in-memory blob URL so the `download` attribute is honoured and custom filenames work regardless of the source URL's origin.

```js
import { ui } from 'ftl-ext-sdk';

// Download from a URL (requires a registered transport — see Transport)
await ui.download.fromUrl(
  'https://cdn.fishtank.live/tts/123456.mp3',
  'my-tts-clip.mp3',
  'audio/mpeg'  // optional, defaults to 'application/octet-stream'
);

// Download bytes you already have
const bytes = new Uint8Array([/* ... */]);
ui.download.saveBytes(bytes, 'data.bin');

// saveBytes also accepts ArrayBuffer or Blob
ui.download.saveBytes(myBlob, 'data.json', 'application/json');
```

`fromUrl` throws if no transport has been registered. `saveBytes` is synchronous and works in any context — it just wraps bytes in a blob and triggers a save dialog.

The default MIME type is `application/octet-stream`, which prompts the browser to save rather than display. Set a specific MIME type if you want the browser to recognise the file (e.g. `audio/mpeg` for MP3).

See [Transport](Transport) for how to register a cross-origin fetch function.
