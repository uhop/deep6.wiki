This module defines the environment and variable-related objects. It is available like that:

```js
import {any} from 'deep6/env.js';
```

The following objects are defined:

- [EnvLike](./env-EnvLike) &mdash; the method contract every environment implementation satisfies (TypeScript-only type).
- [EnvMap](./env-EnvMap) &mdash; the Map-stack implementation, the default used by [unify()](<./unify()>) when no environment is passed; lives in `deep6/env-map.js`.
- [Env](./env-Env) &mdash; the proto-chain sibling implementation.
- [Unifier](./env-Unifier) &mdash; an interface for custom unifiers.
  - [isUnifier(x)](<./env-isUnifier()>) &mdash; returns a truthy value for objects based on `Unifier`.
- [Variable](./env-Variable) &mdash; a class to create variable objects that can be used with any `EnvLike` environment.
  - [isVariable(x)](<./env-isVariable()>) &mdash; returns a truthy value for objects based on `Variable`.
  - [variable([name])](<./env-variable()>) &mdash; creates a variable object.
- [any](./any) (or [\_](./_)) &mdash; special object that matches anything.

Shared primitives (`Unifier`, `Variable`, `_`, `any` and their helpers) also live in `deep6/env-shared.js`. Both `deep6/env.js` and `deep6/env-map.js` re-export them, so existing `import {…} from 'deep6/env.js'` keeps working unchanged.
