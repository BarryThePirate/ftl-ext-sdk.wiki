# Chat Messages

The recommended way to receive chat messages, TTS, and SFX events. The SDK normalises the raw socket data into clean objects, handles array unwrapping, resolves role priority from metadata flags, and deduplicates TTS/SFX events.

Socket listeners start automatically on the first callback registration — no setup step needed.

```js
import { chat } from 'ftl-ext-sdk';

// Chat messages
chat.messages.onMessage((msg) => {
  console.log(`${msg.username}: ${msg.message}`);
  console.log('Role:', msg.role);       // 'staff' | 'mod' | 'fish' | 'grandMarshal' | 'epic' | null
  console.log('Colour:', msg.colour);   // custom username colour or null
  console.log('Avatar:', msg.avatar);   // filename, e.g. "rchl.png"
  console.log('Clan:', msg.clan);
  console.log('Mentions:', msg.mentions); // [{displayName, userId}]

  // Raw socket data is always available if you need it
  console.log('Raw:', msg.raw);
});

// TTS (deduplicated across tts:insert and tts:update)
chat.messages.onTTS((tts) => {
  console.log(`[TTS] ${tts.username} in ${tts.room}: ${tts.message} (${tts.voice})`);
  console.log('Audio ID:', tts.audioId);  // for CDN URL construction
  console.log('Clan:', tts.clanTag);
});

// SFX (deduplicated across sfx:insert and sfx:update)
chat.messages.onSFX((sfx) => {
  console.log(`[SFX] ${sfx.username} in ${sfx.room}: ${sfx.message}`);
  console.log('Audio file:', sfx.audioFile);  // filename from CDN URL
  console.log('Clan:', sfx.clanTag);
});

// Convenience helpers (work on normalised objects)
chat.messages.isStaffMessage(msg);          // boolean
chat.messages.isFishMessage(msg);           // boolean
chat.messages.isModMessage(msg);            // boolean
chat.messages.isHappening(msg);             // boolean
chat.messages.mentionsUser(msg, 'username'); // boolean
```

## Normalised Message Shape

```js
{
  username: "BarryThePirate",       // display name
  message: "Hello world",           // message text
  role: "staff",                    // 'staff' | 'mod' | 'fish' | 'grandMarshal' | 'epic' | null
  colour: "#966b9e",               // custom username colour or null
  avatar: "rchl.png",              // avatar filename (extracted from CDN URL)
  clan: null,                       // clan tag or null
  endorsement: null,                // endorsement badge text or null
  chatRoom: "Global",              // 'Global' | 'Season Pass' | 'Season Pass XL'
  mentions: [                       // normalised mention objects
    { displayName: "someuser", userId: "uuid-..." }
  ],
  raw: { /* original socket data */ },
}
```

## Normalised TTS Shape

```js
{
  username: "SomeUser",
  message: "Hello from TTS",
  voice: "Brainrot",                // voice name
  room: "brrr-5",                   // room code (use player.streams.roomName() to resolve)
  audioId: "abc123",                // TTS ID (CDN URL: https://cdn.fishtank.live/tts/{audioId}.mp3)
  clanTag: null,
  raw: { /* original socket data */ },
}
```

## Normalised SFX Shape

```js
{
  username: "SomeUser",
  message: "Airhorn",               // sound name
  room: "brrr-5",
  audioFile: "Airhorn-123456.mp3",  // filename (CDN URL: https://cdn.fishtank.live/sfx/{audioFile})
  clanTag: null,
  raw: { /* original socket data */ },
}
```

## Role Priority

The SDK resolves the highest-priority role from the socket metadata flags:

`staff` > `mod` > `fish` > `grandMarshal` > `epic` > `null`

A user with both `isAdmin` and `isFish` set to true will have `role: 'staff'`.
