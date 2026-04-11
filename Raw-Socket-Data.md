# Raw Socket Data

If you use [`socket.on()`](Socket) directly instead of [`chat.messages`](Chat-Messages), be aware of these quirks:

- **`chat:message` is array-wrapped:** The data arrives as `[{...}]` not `{...}`. Unwrap with `const msg = Array.isArray(data) ? data[0] : data;`
- **`mentions` contains objects**, not strings: `[{ displayName: "user", userId: "uuid" }]`
- **TTS/SFX events fire on both `:insert` and `:update`**, inconsistently. Listen on both and deduplicate by ID.
- **Role is split across metadata flags** (`isAdmin`, `isMod`, `isFish`, `isGrandMarshall`, `isEpic`). Multiple can be true — resolve by priority.

The [`chat.messages`](Chat-Messages) module handles all of this automatically.
