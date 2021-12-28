`deep6` is a no-dependency ES6 mini-library:

* Advanced deep equivalency for JavaScript structures.
  * Extensible to accommodate custom objects.
* Traversing objects.
  * Extensible deep cloning.
* Written in ES6:
  * Use it in Node or browsers without transpiling.
  * Natively supports `Map`, `Set`, typed arrays.
  * Natively supports symbols and property descriptors.
  * Presented as ES6 modules, yet provides CommonJS modules for convenience.
* Efficient non-recursive algorithms.
  * ~500 tests to ensure correctness.
  * Support for circular dependencies.
  * Support for "loose" comparisons.
* Unification.
  * Identifying and capturing object fragments.

The library is written as a collection of ES6 modules. For convenience, and to support older versions of Node, it provides a collection of CommonJS (`require()`-style) modules as well.

# Documentation

Most popular functions available from the [main module](./Main-module) as named properties:

* [`equal(a, b [, options])`](./equal()) &mdash; deep equality.
  * Also this function is the default export of the module.
* [`match(a, b [, options])`](./match()) (or [`isShape()`](./isShape())) &mdash; object pattern matching.
  * [`any`](./any) (or [`_`](./_)) &mdash; special object that matches anything.
* [`clone(a [, options])`](./clone()) &mdash; deep cloning.

Advanced functionality:

* [env](./env) &mdash; environments and variables:
  * [`Env`](./env:-Env) &mdash; a class to create an environment object.
  * [`Unifier`](./env:-Unifier) &mdash; an interface for custom unifiers.
    * [`isUnifier(x)`](./env:-isUnifier()) &mdash; returns a truthy value for objects based on `Unifier`.
  * [`Variable`](./env:-Variable) &mdash; a class to create variable objects that can be used with `Env`.
    * [`isVariable(x)`](./env:-isVariable()) &mdash; returns a truthy value for objects based on `Variable`.
    * [`variable([name])`](./env:-variable()) &mdash; creates a variable object.
  * [`any`](./any) (or [`_`](./_)) &mdash; special object that matches anything.
* [`unify(a, b [, env] [, options])`](./unify()) &mdash; generalized unification of objects.
* Traverse objects (in `traverse/`):
  * [`walk(o [, options])`](./Traverse:-walk()) &mdash; visit all primitives of an object.
  * [`assemble(o [, env] [, options])`](./Traverse:-assemble()) &mdash; assemble an object resolving variables.
  * [`deref(o [, env] [, options])`](./Traverse:-deref()) &mdash; assemble an object in place resolving variables.
  * [`preprocess(o [, options])`](./Traverse:-preprocess()) &mdash; mark up objects for custom unification.
* Useful unifiers (in `unifiers/`):
  * [`matchConditions(fn)`](./Unifiers:-matchConditions()) &mdash; match if a counterpart satisfies a given function.
  * [`matchInstanceOf(types)`](./Unifiers:-matchInstanceOf()) &mdash; match if a counterpart is of certain instances.
  * [`matchString(regexp [, matches] [, props])`](./Unifiers:-matchString()) &mdash; match if a counterpart satisfies a regular expression.
  * [`matchTypeOf(types)`](./Unifiers:-matchTypeOf()) &mdash; match if a counterpart is of certain type names.
  * [`ref(variable, value)`](./Unifiers:-ref()) &mdash; binds a variable to a value and continue comparing this values against the other object.
* Utilities (in `utils/`):
  * [`replaceVars(strings, ...vars)`](./Utils:-replaceVars()) &mdash; uses a template literal to resolve variables.

# Background

It is the next generation of [heya-unify](https://www.npmjs.com/package/heya-unify), which basic concepts were explained and demonstrated in the following blog posts:

* [Unification for JS](https://www.lazutkin.com/blog/2014/05/18/unification-for-js/).
* [When to unify in JS](https://www.lazutkin.com/blog/2014/06/05/when-to-unify-in-js/).
* [heya-unify: custom unification](https://www.lazutkin.com/blog/2014/06/10/heya-unify-custom-unification/).
* [heya-unify: incomplete objects](https://www.lazutkin.com/blog/2014/06/18/heya-unify-incomplete-objects/).
* [heya-unify: back to JS](https://www.lazutkin.com/blog/2014/07/11/heya-unify-back-to-js/).
