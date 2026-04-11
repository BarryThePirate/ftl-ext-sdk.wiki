# Ui Toasts

Show your own toast notifications, styled to match the site's own toasts.

```js
import { ui } from 'ftl-ext-sdk';

const id = ui.toasts.notify('Hello!', {
  description: 'This is a toast',
  type: 'success',    // 'default' | 'success' | 'error' | 'info'
  duration: 5000,     // ms (0 for persistent)
});

ui.toasts.dismiss(id);
```
