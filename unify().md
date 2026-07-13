This is the most important algorithm of this package. It implements the first-order [unification](<https://en.wikipedia.org/wiki/Unification_(computer_science)>) algorithm using [environments](./env-Env) and [variables](./env-Variable).

The unification can be imagined as an advanced version of deep equivalence. It works like that when no variables are used. With variables, it allows ignoring parts of objects or saving them to be retrieved later.

The function can deal with incomplete (open) objects and circular references. See [Wrapping](./Wrapping) for details on open/soft matching modes.

Out of the box it can compare all builtin JavaScript types (numbers, strings, boolean values, symbols, bigints, undefined values), arrays, common objects, and objects of the following builtin classes: `Date`, `RegExp`, `Int8Array`, `Uint8Array`, `Uint8ClampedArray`, `Int16Array`, `Uint16Array`, `Int32Array`, `Uint32Array`, `Float32Array`, `Float64Array`, `BigInt64Array`, `BigUint64Array`, `DataView`, `ArrayBuffer`, `Set`, `Map`, `URL`. This list can be extended for any custom class.

It is defined in [`unify`](./unify) and can be accessed like that:

```js
import unify from 'deep6/unify.js';
```

The [main module](./Main-module) provides handy helpers based on `unify()`:

- [equal()](<./equal()>) for deep equivalence.
- [match()](<./match()>) or [isShape()](<./isShape()>) for pattern matching.

# Introduction

```js
import {unify, open, variable, any} from 'deep6/unify.js';

const x = {a: 1, b: 2, c: ['hi!', 42, null, {}]};

// deep equivalence
!!unify(x, {b: 2, a: 1, c: ['hi!', 42, null, {}]}); // true

// pattern matching
!!unify(x, open({a: 1})); // true
!!unify(x, open({b: 2})); // true
!!unify(x, open({z: 1})); // false
!!unify(x, open({a: 2})); // false

const z = {},
  w = {};
z.z = z;
w.z = w;

// circular dependencies
!!unify(z, w, {circular: true}); // true

const v1 = variable(),
  v2 = variable(),
  v3 = variable();

// variables
const env = unify(x, {a: v1, b: v2, c: v3}); // truth
v1.get(env); // 1
v2.get(env); // 2
v3.get(env); // ['hi!', 42, null, {}]

// anyvar
!!unify(x, {b: any, a: 1, c: any}); // true
```

# API

## `unify(l, r [, env] [, options])`

Arguments:

- `l` &mdash; a required left value. It can be anything.
- `r` &mdash; a required right value. It can be anything.
- `env` &mdash; an optional environment object ([EnvLike](./env-EnvLike)) with existing variable bindings, or an options object.
  - When an options object is passed here, it is used as `options` and no existing environment is used.
- `options` &mdash; an optional object. The following optional properties are recognized:
  - `circular` &mdash; cycle handling. When `true`, the cheapest cycle-safe algorithm is used (currently `'bisimulation'`). Named modes select the exact semantics:
    - `'bisimulation'` &mdash; only unfolded values count: shared references compare equal to fresh copies, and cycles compare equal whenever they unfold to the same infinite tree (`1`-cycle equals `2`-cycle). See [bisimulation](https://en.wikipedia.org/wiki/Bisimulation).
    - `'closure'` &mdash; unfolded values must match **and** cycles must close at the same depths on both sides (`1`-cycle differs from `2`-cycle); sharing is still forgiven. Matches Node's `util.isDeepStrictEqual` semantics, except deep6 is stricter when only one side closes a loop at a shared node.
    - `'graph'` &mdash; pointer structure is compared: sharing and cycle shape must match exactly (a shared node is not equal to two identical copies). See [graph isomorphism](https://en.wikipedia.org/wiki/Graph_isomorphism) &mdash; here decided in linear time because the walk pairs nodes deterministically from the roots.
    - Without any of these, circular structures will cause an infinite loop.
  - `symbols` &mdash; a boolean flag. When `true`, symbol properties are compared.
  - `loose` &mdash; a boolean flag. When `true`, primitives are compared with `==` rather than `===`.
  - `ignoreFunctions` &mdash; a boolean flag. When `true`, function values are treated as equivalent.
  - `signedZero` &mdash; a boolean flag. When `true`, `+0` and `-0` are treated as different values.
  - `openObjects` &mdash; a boolean flag. When `true`, plain objects are compared in "open" mode (extra properties allowed).
  - `openArrays` &mdash; a boolean flag. When `true`, arrays are compared in "open" mode (extra elements allowed).
  - `openMaps` &mdash; a boolean flag. When `true`, Maps are compared in "open" mode (extra entries allowed).
  - `openSets` &mdash; a boolean flag. When `true`, Sets are compared in "open" mode (extra elements allowed).

Returns the environment ([EnvLike](./env-EnvLike); a new [EnvMap](./env-EnvMap) when none was passed) with variable bindings on success, or `null` on failure.

## `unify.registry`

A flat array of Constructor/handler pairs used to unify registered types: `[Type1, handler1, Type2, handler2, ...]`.

Each handler has the signature `(l, r, ls, rs, env) => boolean`. It should return `true` on success and `false` on failure. To delegate deep comparison of sub-values, push them to `ls` and `rs`.

Built-in entries handle: `Date`, `RegExp`, typed arrays, `DataView`, `ArrayBuffer`, `Set`, `Map`, `URL`.

Plain objects (prototype `Object.prototype` or `null`) and arrays are fast-pathed and skip the registry. To match plain objects by a custom criterion, use `unify.filters` instead.

Extend with:

```js
unify.registry.push(MyClass, (l, r, ls, rs, env) => {
  if (!(l instanceof MyClass) || !(r instanceof MyClass)) return false;
  ls.push(l.value);
  rs.push(r.value);
  return true;
});
```

## `unify.filters`

A flat array of predicate/handler pairs: `[test1, handler1, test2, handler2, ...]`.

Each test has the signature `(l, r) => boolean` and determines whether the handler should run. Each handler has the signature `(l, r, ls, rs, env) => boolean`.

Filters are checked after the registry. They are useful when matching is not based on `instanceof` but on some other property.

```js
unify.filters.push(
  (l, r) => l.flag || r.flag, // test
  (l, r, ls, rs, env) => {
    // handler
    ls.push(l.name);
    rs.push(r.name);
    return true;
  }
);
```
