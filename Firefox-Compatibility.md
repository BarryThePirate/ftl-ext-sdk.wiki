# Firefox Compatibility

Firefox content scripts run in a separate JavaScript realm from the page. This causes three issues you'll need to handle.

## 1. Socket.IO Binary Data (ArrayBuffer cross-realm failure)

WebSocket binary data arrives as an `ArrayBuffer` from the page's realm. Libraries like `engine.io-parser` and `notepack.io` use `instanceof ArrayBuffer` checks, which fail across realms.

**Symptoms:** Socket connects briefly then disconnects with `parse error` in a loop.

**Fix:** Add this Rollup plugin to patch `instanceof` checks at bundle time:

```js
function firefoxArrayBufferFix() {
    return {
        name: 'firefox-arraybuffer-fix',
        renderChunk(code) {
            let patched = code;
            let patchCount = 0;

            patched = patched.replace(
                /if \(data instanceof ArrayBuffer\) \{\s*\/\/ from HTTP long-polling \(base64\) or WebSocket \+ binaryType "arraybuffer"/g,
                (match) => { patchCount++; return 'if (data instanceof ArrayBuffer || Object.prototype.toString.call(data) === "[object ArrayBuffer]") {\n                // from HTTP long-polling (base64) or WebSocket + binaryType "arraybuffer"'; }
            );

            patched = patched.replace(
                /if \(buffer instanceof ArrayBuffer\) \{/g,
                (match) => { patchCount++; return 'if (buffer instanceof ArrayBuffer || Object.prototype.toString.call(buffer) === "[object ArrayBuffer]") {'; }
            );

            if (patchCount > 0) {
                console.log(`[firefox-arraybuffer-fix] Applied ${patchCount} patches`);
                return { code: patched, map: null };
            }

            console.warn('[firefox-arraybuffer-fix] WARNING: No patterns found!');
            return null;
        },
    };
}
```

No effect on Chrome where `instanceof` works across realms.

## 2. CustomEvent Detail (cross-realm property access)

The page's JavaScript can't read `detail` on a `CustomEvent` created in the content script's realm.

**Dispatching events:**

```js
function dispatchPageEvent(eventName, detail = {}) {
    const safeDetail = typeof cloneInto === 'function'
        ? cloneInto(detail, document.defaultView)
        : detail;
    document.dispatchEvent(new CustomEvent(eventName, { detail: safeDetail }));
}
```

**Reading events:**

```js
document.addEventListener('modalOpen', (e) => {
    let detail;
    try {
        detail = e.detail ? JSON.parse(JSON.stringify(e.detail)) : {};
    } catch {
        detail = {};
    }
});
```

## 3. Socket Connect Timeout

Wrap the connect call with a timeout so a failed socket doesn't block the rest of your extension:

```js
try {
    await Promise.race([
        socket.connect(io, msgpackParser, { token: null }),
        new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), 10000)),
    ]);
} catch (err) {
    console.warn('Socket failed:', err.message);
}
```
