The main module exposes the following exports:

* [`equal(a, b [, options])`](./equal()) &mdash; deep equality.
* [`match(a, b [, options])`](./match()) (or [`isShape()`](./isShape())) &mdash; object pattern matching.
  * [`any`](./any) (or [`_`](./_)) &mdash; special object that matches anything.
* [`clone(a [, options])`](./clone()) &mdash; deep cloning.

The default export of the module is [`equal()`](./equal()).