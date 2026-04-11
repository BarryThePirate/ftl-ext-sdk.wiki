# Site

Environment detection and ready-state utilities.

```js
import { site } from 'ftl-ext-sdk';

site.getSiteVersion();   // 'current' | 'classic' | 'unknown'
site.isCurrent();        // true on fishtank.live
site.isClassic();        // true on classic.fishtank.live
site.isMobile();         // true on small screens
site.isSiteReady();      // true when key elements are present

// Wait for site to be ready before initialising
site.whenReady(() => {
  console.log('Site is ready!');
});

// Detect the logged-in user
site.getCurrentUsername();  // string or null
site.onUserDetected((username) => {
  console.log('Logged in as:', username);
});

// Detect the logged-in user's UUID (from auth cookie)
site.getCurrentUserId();   // string or null
site.onUserIdDetected((userId) => {
  console.log('User ID:', userId);
});
```
