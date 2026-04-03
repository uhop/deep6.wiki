This function is used to determine if an object is of [Variable](./env:-Variable) class. It is used internally by [unify()](<./unify()>).

`isVariable()` is defined in [env](./env) and can be accessed like that:

```js
import {isVariable} from 'deep6/env.js';
```

The current implementation:

```js
const isVariable = x => x instanceof Variable;
```

Example of use:

```js
import {isVariable, variable} from 'deep6/env.js';

const x = variable();

isVariable(x); // true
isVariable(1); // false
```
