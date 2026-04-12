# Debug

Toggle the SDK's routine lifecycle logging at runtime. Disabled by default, so consumers don't see noise from connects, disconnects, room subscriptions, or toast observer startup unless they opt in.

Errors and warnings are NOT gated by this flag — anything that indicates a real problem is always visible.

```js
import { debug } from 'ftl-ext-sdk';

debug.enable();   // turn on lifecycle logs
debug.disable();  // turn them off (default)
debug.isEnabled(); // boolean
```

## What gets gated

When disabled (default), these messages are suppressed:

- `[ftl-ext-sdk] Socket connected (anonymous|authenticated)`
- `[ftl-ext-sdk] Socket disconnected: <reason>`
- `[ftl-ext-sdk] Forcing socket reconnect`
- `[ftl-ext-sdk] Subscribed to room: <name>`
- `[ftl-ext-sdk] Room "<name>" disconnected: <reason>`
- `[ftl-ext-sdk] Unsubscribed from room: <name>`
- `[ftl-ext-sdk] Toast observer started ...`
- `[ftl-ext-sdk] Toast observer stopped`

When enabled, all of the above print as normal.

## What stays visible

Everything that signals a problem:

- `console.warn` for connection errors, auth failures, room subscription timeouts
- `console.warn` for cookie read failures
- `console.warn` for misuse (subscribing before connect, etc.)
- Any `console.error` calls

This means you can ship `debug.disable()` (or just leave it default) in production without losing visibility on real failures.

## Typical usage

Mirror your extension's own DEBUG flag into the SDK so they stay in sync:

```js
import { debug } from 'ftl-ext-sdk';

const DEBUG = false;

if (DEBUG) debug.enable();
```

Flip `DEBUG` to `true` during development and you'll see both your own logs and the SDK's lifecycle events. Flip it back for release and the console stays clean.
