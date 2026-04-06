This module defines the unification function and related objects. It is available like that:

```js
import unify from 'deep6/unify.js';
```

The following objects are exported:

- Properties defined in [env](./env), which are passed through for the convenience:
  - [Env](./env-Env) &mdash; a class to create an environment object.
  - [Unifier](./env-Unifier) &mdash; an interface for custom unifiers.
    - [isUnifier(x)](<./env-isUnifier()>) &mdash; returns a truthy value for objects based on `Unifier`.
  - [Variable](./env-Variable) &mdash; a class to create variable objects that can be used with `Env`.
    - [isVariable(x)](<./env-isVariable()>) &mdash; returns a truthy value for objects based on `Variable`.
    - [variable([name])](<./env-variable()>) &mdash; creates a variable object.
  - [any](./any) (or [\_](./_)) &mdash; special object that matches anything.
- [open()](<./unify-open()>) &mdash; wraps an object to be treated as "open".
  - [isOpen()](<./unify-isOpen()>) &mdash; checks, if an object is wrapped as "open".
- [soft()](<./unify-soft()>) &mdash; wraps an object to be treated as "soft".
  - [isSoft()](<./unify-isSoft()>) &mdash; checks, if an object is wrapped as "soft".
- [isWrapped()](<./unify-isWrapped()>) &mdash; checks, if an object is wrapped.
- `unify.registry` &mdash; flat array of Constructor/handler pairs for custom type unification. See [unify()](<./unify()>).
- `unify.filters` &mdash; flat array of predicate/handler pairs for custom filter-based unification. See [unify()](<./unify()>).

The default export of the module is [`unify()`](<./unify()>).
