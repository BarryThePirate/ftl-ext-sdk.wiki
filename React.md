# React

Walk the React fiber tree to find components and their state without depending on DOM structure. Advanced — most extensions won't need this.

```js
import { react } from 'ftl-ext-sdk';

react.isAvailable();
react.getReactFiberKey();
react.getFiber(someElement);
react.getProps(someElement);

// Walk the fiber tree
react.walkFiberUp(element, (fiber) => fiber.memoizedProps?.someProp);
react.walkFiberDown(fiber, (fiber) => fiber.type === 'SomeComponent');

// Find hook state
react.findHookState(fiber, (state) => state?.someField === 'value');

// Search the entire tree from root
react.findInTree((fiber) => fiber.memoizedProps?.targetProp);
```
