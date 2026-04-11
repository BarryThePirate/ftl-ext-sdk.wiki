# Ui Toast Observer

Watch for the site's own toast notifications (admin messages, item drops, crafting alerts).

```js
import { ui } from 'ftl-ext-sdk';

// Wait for the toast container, then start observing
await ui.toastObserver.waitAndObserve();

ui.toastObserver.onToast((toast) => {
  console.log('Title:', toast.title);
  console.log('Description:', toast.description);
  console.log('Image:', toast.imageUrl);
});

ui.toastObserver.isObserving();
ui.toastObserver.stopObserving();
```
