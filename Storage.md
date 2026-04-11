# Storage

Namespaced localStorage wrapper. All keys are prefixed with `ftl-sdk:` to avoid collisions with the site's own data.

```js
import { storage } from 'ftl-ext-sdk';

storage.set('myKey', { some: 'data' });
storage.get('myKey');          // { some: 'data' }
storage.get('missing', []);    // [] (default value)
storage.remove('myKey');
storage.keys();                // ['myKey', ...]
storage.clear();               // clears only SDK keys
```
