This function compares two JavaScript objects for deep equivalency. It can handle objects with circular dependencies.

# Introduction

```js
import equal from 'deep6';
// or: import {equal} from 'deep6';

equal({a: [1]}, {a: [1]}); // true
equal({a: [1]}, {a: [2]}); // false
equal({a: [1]}, {b: [1]}); // false
```

# API

## `equal(a, b [, options])`

Arguments:

- `a` &mdash; a required argument. It can be anything.
- `b` &mdash; a required argument. It can be anything.
- `options` &mdash; an optional object. The following optional properties are recognized:
  - `circular` &mdash; cycle handling. When `true`, the cheapest cycle-safe algorithm is used (currently `'bisimulation'`); the named modes `'bisimulation'` | `'closure'` | `'graph'` select exact semantics &mdash; see [unify()](<./unify()>) for the full description.
    - It is totally safe to turn it on for all objects, but checks will require more memory and more CPU.
      In some cases, for performance reasons, you may want to turn it off.
  - `symbols` &mdash; a boolean flag. When `true`, symbol properties would be checked for equivalency as well.
    - Normally symbol properties are hidden from enumerating using classical means.
  - `ignoreFunctions` &mdash; a boolean flag. When `true`, if both properties are functions, they are assumed to be equivalent automatically.
  - `loose` &mdash; a boolean flag. When `true`, primitives are compared with `==` rather than `===`.
  - `signedZero` &mdash; a boolean flag. When `true`, `+0` and `-0` are treated as different values.
  - Any other properties documented in [unify()](<./unify()>).

  The default: `{circular: true}`.

The function returns a boolean value, which indicates the equivalence of its first two arguments.

# Notes

Implemented using [unify()](<./unify()>):

```js
const defaultOptions = {circular: true};
const equal = (a, b, options = defaultOptions) => !!unify(a, b, null, options);
```
