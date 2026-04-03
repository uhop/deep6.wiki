Checks if a value is wrapped as "open".

# Introduction

Type guard function to check if a value was wrapped with [open()](<./unify-open()>).

```js
import {open, isOpen} from 'deep6/unify.js';

const wrapped = open({a: 1});
isOpen(wrapped); // true
isOpen({a: 1}); // false - plain object
isOpen(null); // false
```

# API

## `isOpen(o)`

Arguments:

- `o` — any value to check.

Returns `true` if `o` is a Wrap instance with type `'open'`, `false` otherwise.

# Details

Useful for:

- Type checking before unification
- Debugging pattern structures
- Conditional logic based on open/closed semantics

# See Also

- [open()](<./unify-open()>) — wrap an object as "open".
- [isSoft()](<./unify-isSoft()>) — check if wrapped as "soft".
- [isWrapped()](<./unify-isWrapped()>) — check if wrapped (any type).
