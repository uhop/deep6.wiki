This function is used to determine if an object supports a [Unifier](./env:-Unifier) protocol.

It is defined in [env](./env) and can be accessed like that:

```js
import {isUnifier} from 'deep6/env.js';
```

The current implementation:

```js
const isUnifier = x => x instanceof Unifier;
```
