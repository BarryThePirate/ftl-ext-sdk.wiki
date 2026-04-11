# Ui Keyboard

Register keyboard shortcuts that automatically respect input focus.

```js
import { ui } from 'ftl-ext-sdk';

// Register a shortcut (auto-skips when user is typing)
const unsub = ui.keyboard.register('my-shortcut', { key: 'e' }, () => {
  console.log('E pressed!');
});

// With modifiers
ui.keyboard.register('save', { key: 's', ctrl: true }, () => {
  console.log('Ctrl+S pressed!');
});

// Stop the event from reaching other handlers
ui.keyboard.register('intercept-t', { key: 't', stopPropagation: true }, () => {
  console.log('T intercepted — site handler will not fire');
});

// The callback receives the keyboard event for conditional logic
ui.keyboard.register('conditional', { key: 'x' }, (e) => {
  if (someCondition) {
    e.stopImmediatePropagation();
  }
});

// Unregister
unsub();
ui.keyboard.unregister('my-shortcut');
ui.keyboard.getRegistered();  // list all
ui.keyboard.unregisterAll();  // remove all
```

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `key` | *(required)* | Key to listen for (e.g. `'e'`, `'escape'`, `'f'`) |
| `ctrl` | `false` | Require Ctrl key |
| `alt` | `false` | Require Alt key |
| `shift` | `false` | Require Shift key |
| `meta` | `false` | Require Meta/Cmd key |
| `skipInputs` | `true` | Don't fire when user is typing in an input/textarea |
| `preventDefault` | `true` | Call `e.preventDefault()` on match |
| `stopPropagation` | `false` | Call `e.stopImmediatePropagation()` on match |
