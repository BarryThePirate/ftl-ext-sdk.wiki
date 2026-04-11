# Events

Open, close, and observe site modals.

```js
import { events } from 'ftl-ext-sdk';

// Open/close modals
events.openModal('craftItem', { someData: true });
events.closeModal();
events.isModalOpen();

// Watch for specific modals
const unsub = events.onModalOpen('craftItem', (modalElement, data) => {
  // Inject your content into the modal
});

// Watch all modal events
events.onModalEvent((action, detail) => {
  // action: 'open' | 'close' | 'confirm'
});
```

See also: [Ui Modals](Ui-Modals) for higher-level helpers like `injectIntoModal` and `waitForClose`.
