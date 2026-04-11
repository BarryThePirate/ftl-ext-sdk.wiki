# Ui Modals

Higher-level helpers for working with site modals. For opening, closing, and observing modals, see [Events](Events).

```js
import { ui } from 'ftl-ext-sdk';

// Inject content into the current modal
ui.modals.injectIntoModal(myElement, { position: 'append' });
ui.modals.injectIntoModal('<p>Hello</p>', { position: 'prepend', id: 'my-content' });

// Wait for modal to close
await ui.modals.waitForClose();
```
