# deep6

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/deep6.svg
[npm-url]: https://npmjs.org/package/deep6
[node-ci-img]: https://github.com/uhop/deep6/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/deep6/actions/workflows/tests.yml

# About

`deep6` is a no-dependency ES6 mini-library:

- Advanced deep equivalency for JavaScript structures.
  - Extensible to accommodate custom objects.
- Traversing objects.
  - Extensible deep cloning.
- Written in ES6:
  - Use it in Node or browsers without transpiling.
  - Natively supports `Map`, `Set`, typed arrays.
  - Natively supports symbols and property descriptors.
  - Presented as ES6 modules.
- Efficient non-recursive algorithms.
  - ~550 tests to ensure correctness.
  - Support for circular dependencies.
  - Support for "loose" comparisons.
- Unification.
  - Identifying and capturing object fragments.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/deep6)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fdeep6&type=wikis).

# Documentation

Most popular functions available from the [main module](./Main-module) as named properties:

- [equal(a, b [, options])](<./equal()>) &mdash; deep equality.
  - Also this function is the default export of the module.
- [match(a, b [, options])](<./match()>) (or [isShape()](<./isShape()>)) &mdash; object pattern matching.
  - [any](./any) (or [\_](./_)) &mdash; special object that matches anything.
- [clone(a [, options])](<./clone()>) &mdash; deep cloning.

Advanced functionality:

- [env](./env) &mdash; environments and variables:
  - [EnvLike](./env-EnvLike) &mdash; the method contract every environment implementation satisfies.
  - [EnvMap](./env-EnvMap) &mdash; the Map-stack implementation, the default; faster on accumulating-symbol workloads.
  - [Env](./env-Env) &mdash; the proto-chain sibling implementation.
  - [Unifier](./env-Unifier) &mdash; an interface for custom unifiers.
    - [isUnifier(x)](<./env-isUnifier()>) &mdash; returns a truthy value for objects based on `Unifier`.
  - [Variable](./env-Variable) &mdash; a class to create variable objects that can be used with any `EnvLike` environment.
    - [isVariable(x)](<./env-isVariable()>) &mdash; returns a truthy value for objects based on `Variable`.
    - [variable([name])](<./env-variable()>) &mdash; creates a variable object.
  - [any](./any) (or [\_](./_)) &mdash; special object that matches anything.
- [unify(a, b [, env] [, options])](<./unify()>) &mdash; generalized unification of objects; the [unify](./unify) module page lists everything it re-exports.
  - [Wrapping](./Wrapping) &mdash; the concept behind open/soft matching.
  - [open(o)](<./unify-open()>) / [soft(o)](<./unify-soft()>) &mdash; wrap objects for open/soft matching.
  - [isOpen(x)](<./unify-isOpen()>), [isSoft(x)](<./unify-isSoft()>), [isWrapped(x)](<./unify-isWrapped()>) &mdash; wrapper predicates.
- Traverse objects (in `traverse/`):
  - [walk(o [, options])](<./traverse-walk()>) &mdash; visit all primitives of an object.
  - [clone(source [, env] [, options])](<./traverse-clone()>) &mdash; deep cloning with full control (underlying implementation).
  - [assemble(o [, env] [, options])](<./traverse-assemble()>) &mdash; assemble an object resolving variables.
  - [deref(o [, env] [, options])](<./traverse-deref()>) &mdash; dereference variables in an object in place.
  - [preprocess(o [, options])](<./traverse-preprocess()>) &mdash; mark up objects for custom unification.
- Useful unifiers (in `unifiers/`):
  - [matchCondition(fn)](<./unifiers-matchCondition()>) &mdash; match if a counterpart satisfies a given function.
  - [matchInstanceOf(types)](<./unifiers-matchInstanceOf()>) &mdash; match if a counterpart is of certain instances.
  - [matchString(regexp [, matches] [, props])](<./unifiers-matchString()>) &mdash; match if a counterpart satisfies a regular expression.
  - [matchTypeOf(types)](<./unifiers-matchTypeOf()>) &mdash; match if a counterpart is of certain type names.
  - [ref(variable, value)](<./unifiers-ref()>) &mdash; binds a variable to a value and continue comparing this values against the other object.
- Utilities (in `utils/`):
  - [replaceVars(env)](<./utils-replaceVars()>) &mdash; creates a template literal function that resolves variables.

# Background

It is the next generation of [heya-unify](https://www.npmjs.com/package/heya-unify), which basic concepts were explained and demonstrated in the following blog posts:

- [Unification for JS](https://www.lazutkin.com/blog/2014-05-18-unification-for-js).
- [When to unify in JS](https://www.lazutkin.com/blog/2014-06-05-when-to-unify-in-js).
- [heya-unify: custom unification](https://www.lazutkin.com/blog/2014-06-10-heya-unify-custom-unification).
- [heya-unify: incomplete objects](https://www.lazutkin.com/blog/2014-06-18-heya-unify-incomplete-objects).
- [heya-unify: back to JS](https://www.lazutkin.com/blog/2014-07-11-heya-unify-back-to-js).
