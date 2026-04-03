This function is used to determine if an object supports a [Unifier](./env:-Unifier) protocol. It can be used by custom unifiers in some rare cases. It is used internally by [unify()](<./unify()>).

`isUnifier()` is defined in [env](./env) and can be accessed like that:

```js
import {isUnifier} from 'deep6/env.js';
```

The current implementation:

```js
const isUnifier = x => x instanceof Unifier;
```

Example of use:

```js
import {isUnifier, variable} from 'deep6/env.js';

const x = variable();

isUnifier(x); // true
isUnifier(1); // false
```
