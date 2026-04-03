Creates a deep clone of a JavaScript object with support for circular references, custom types, and variables.

# Introduction

This is the underlying implementation used by the main [clone()](<./clone()>) function. It provides more control over the cloning process through options and custom processors.

```js
import clone from 'deep6/traverse/clone.js';

const original = {a: 1, b: {c: 2}, d: new Date()};
const cloned = clone(original);

// cloned is a deep copy with new Date instance
```

# API

## `clone(source [, contextOrEnv] [, options])`

Arguments:

- `source` — a required value to clone. It can be anything.
- `contextOrEnv` — an optional environment or context object (deprecated, use options instead).
- `options` — an optional object. The following optional properties are recognized:
  - `circular` — a boolean flag. When `true`, handles circular references correctly.
  - `symbols` — a boolean flag. When `true`, clones symbol properties.
  - `allProps` — a boolean flag. When `true`, clones non-enumerable properties.
  - `loose` — a boolean flag. When `true`, uses loose equality for primitives.
  - `ignoreFunctions` — a boolean flag. When `true`, ignores function properties.
  - `context` — a custom context object for processors.
  - `processObject` — a custom object processor function.
  - `processOther` — a custom value processor function.
  - `processCircular` — a custom circular reference processor.

The function returns a deep clone of `source`.

# Registry

The clone module exports a `registry` for extending clone behavior:

```js
import clone from 'deep6/traverse/clone.js';

// Add custom type cloning
clone.registry.push(MyClass, (val, context) => {
  context.stackOut.push(new MyClass(val.data));
});
```

Built-in registry handles: `Array`, `Date`, `RegExp`, `Map`, `Set`, `Promise`, `Variable`, typed arrays, `ArrayBuffer`, `DataView`, and `Unifier`.

# Notes

Implemented using [walk()](<./traverse-walk()>).

