This module defines the environment and variable-related objects. It is available like that:

```js
import {any} from 'deep6/env.js';
```

The following objects are defined:

* [`Env`](./env:-Env) &mdash; a class to create an environment object.
* [`Unifier`](./env:-Unifier) &mdash; an interface for custom unifiers.
  * [`isUnifier(x)`](./env:-isUnifier()) &mdash; returns a truthy value for objects based on `Unifier`.
* [`Variable`](./env:-Variable) &mdash; a class to create variable objects that can be used with `Env`.
  * [`isVariable(x)`](./env:-isVariable()) &mdash; returns a truthy value for objects based on `Variable`.
  * [`variable([name])`](./env:-variable()) &mdash; creates a variable object.
* [`any`](./any) (or [`_`](./_)) &mdash; special object that matches anything.