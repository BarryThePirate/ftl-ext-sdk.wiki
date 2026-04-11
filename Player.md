# Player

Video player and stream/room name resolution.

```js
import { player } from 'ftl-ext-sdk';

// Room names
player.streams.fetchRoomNames();             // fetch from API (cached in localStorage)
player.streams.roomName('brrr-5');           // 'Bar' (human-readable)
player.streams.getRoomMap();                 // full map
player.streams.isPlayerOpen();
player.streams.getPlayerElement();

// Video
player.video.getElement();
player.video.toggleFullscreen();
player.video.isFullscreen();
```
