`deep6` is a no-dependency ES6 mini-library:

* Advanced deep equivalency for JavaScript structures.
  * Extensible to accommodate custom objects.
* Traversing objects.
  * Extensible deep cloning.
* Written in ES6:
  * Use it in Node or browsers without transpiling.
  * Natively supports `Map`, `Set`, typed arrays.
  * Natively supports symbols and property descriptors.
  * Provides CommonJS modules for convenience.
* Unification.
  * Identifying and capturing object fragments.
* Efficient non-recursive algorithms.
  * ~500 tests to ensure correctness.

The library is written as a collection of ES6 modules. For convenience, and to support older versions of Node, it provides a collection of CommonJS (`require()`-style) modules as well.

# Documentation

TBD

# Background

It is the next generation of [heya-unify](https://www.npmjs.com/package/heya-unify), which basic concepts were explained and demonstrated in the following blog posts:

* [Unification for JS](https://www.lazutkin.com/blog/2014/05/18/unification-for-js/).
* [When to unify in JS](https://www.lazutkin.com/blog/2014/06/05/when-to-unify-in-js/).
* [heya-unify: custom unification](https://www.lazutkin.com/blog/2014/06/10/heya-unify-custom-unification/).
* [heya-unify: incomplete objects](https://www.lazutkin.com/blog/2014/06/18/heya-unify-incomplete-objects/).
* [heya-unify: back to JS](https://www.lazutkin.com/blog/2014/07/11/heya-unify-back-to-js/).
