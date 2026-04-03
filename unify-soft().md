Wraps an object to be treated as "soft" during unification.

# Introduction

Marks an object as "soft" - a variant of open matching that is more permissive. Unlike "open" which requires exact value matches for existing properties, "soft" allows more flexible matching semantics.

```js
import {soft} from 'deep6/unify.js';
import unify from 'deep6/unify.js';

// Soft pattern allows more flexible matching
const pattern = soft({a: 1, b: 2});

unify({a: 1, b: 2, c: 3}, pattern); // truthy - extra properties allowed
unify({a: 1, b: 2}, pattern); // truthy
```

# API

## `soft(o)`

Arguments:

- `o` — a required object to wrap. Can be a plain object, array, Map, or Set.

Returns a wrapped version of `o` that will be treated as "soft" during unification.

# Details

Soft matching is primarily used internally for preprocessing patterns. When an object is marked as "soft":

- It can match counterparts with additional properties/elements (like "open")
- The matching semantics are more relaxed for certain edge cases
- Used by [preprocess()](<./traverse-preprocess()>) when preparing patterns

# See Also

- [isSoft()](<./unify-isSoft()>) — check if an object is wrapped as soft.
- [open()](<./unify-open()>) — wrap an object as "open".
- [isWrapped()](<./unify-isWrapped()>) — check if an object is wrapped.
