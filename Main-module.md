The main module exposes commonly used objects defined in other modules. It is available like that:

```js
import equal, {clone} from 'deep6';
```

the following exports:

- [`equal(a, b [, options])`](<./equal()>) &mdash; deep equality.
- [`match(a, b [, options])`](<./match()>) (or [`isShape()`](<./isShape()>)) &mdash; object pattern matching.
  - [`any`](./any) (or [`_`](./_)) &mdash; special object that matches anything.
- [`clone(a [, options])`](<./clone()>) &mdash; deep cloning.

The default export of the module is [`equal()`](<./equal()>).
