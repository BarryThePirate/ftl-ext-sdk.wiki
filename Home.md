<h1 align="center">Fishtank Live Extended SDK (ftl-ext-sdk) Wiki</h1>

<div align="center">

General-purpose SDK for building browser extensions and Tampermonkey/Greasemonkey userscripts for [fishtank.live](https://fishtank.live).

For installation and a quick-start example, see the [README on the main repo](https://github.com/BarryThePirate/ftl-ext-sdk).

</div>

## Modules

### Core

- **[Site](Site)** — Detect site version, ready state, and the logged-in user
- **[Socket](Socket)** — Socket.IO connection to the fishtank.live WebSocket server
- **[Events](Events)** — Open, close, and observe site modals
- **[Dom](Dom)** — Stable element selectors and DOM observation helpers
- **[Storage](Storage)** — Namespaced localStorage wrapper
- **[Transport](Transport)** — Cross-origin fetch layer
- **[React](React)** — Walk the React fiber tree (advanced)
- **[Debug](Debug)** — Toggle SDK lifecycle logging

### Archives

- **[Archives](Archives)** — Season archive listings, signed watch URLs, and schedule helpers

### Chat

- **[Chat Store](Chat-Store)** — Direct Zustand store access for filtering and modifying messages
- **[Chat Messages](Chat-Messages)** — Normalised chat, TTS, and SFX events from Socket.IO
- **[Chat Rooms](Chat-Rooms)** — Subscribe to Season Pass and Season Pass XL rooms
- **[Chat Input](Chat-Input)** — Helpers for the chat input field

### UI

- **[Ui Modals](Ui-Modals)** — Inject content into site modals
- **[Ui Keyboard](Ui-Keyboard)** — Register keyboard shortcuts
- **[Ui Toasts](Ui-Toasts)** — Show your own toast notifications
- **[Ui Toast Observer](Ui-Toast-Observer)** — Watch the site's own toasts
- **[Ui Download](Ui-Download)** — Trigger browser file downloads

### Player

- **[Player](Player)** — Video element and stream/room name resolution

## Guides

- **[Firefox Compatibility](Firefox-Compatibility)** — Required reading if you target Firefox
- **[Raw Socket Data](Raw-Socket-Data)** — Quirks of the underlying socket events
