This is a convenient factory function for [Variable](./env:-Variable) objects.

`variable()` is defined in [env](./env) and can be accessed like that:

```js
import {variable} from 'deep6/env.js';
```

The current implementation:

```js
const variable = name => new Variable(name);
```

Example of use:

```js
import {variable} from 'deep6/env.js';

const x = variable(),
  y = variable('pilot'),
  z = variable(Symbol.for('trend'));
```
