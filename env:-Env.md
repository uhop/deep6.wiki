This class is used to create environment objects. An environment allows binding variables to values or other variables, check if a variable is bound (only unbound variables can be bound), and rollback bindings in a generational fashion.

It is defined in [`env`](./env) and can be accessed like that:

```js
import {Env} from 'deep6/env.js';
```

# Introduction

```js
const env = new Env();

env.isBound('a'); // false
env.isBound('b'); // false
env.isBound('c'); // false

// push a generation frame
env.push();

env.bindVal('a', 1);

env.isBound('a'); // true
env.isBound('b'); // false
env.isBound('c'); // false

env.get('a');     // 1

// push a generation frame
env.push();

env.isBound('a'); // true
env.isBound('b'); // false
env.isBound('c'); // false

env.bindVar('c', 'b');

env.isBound('a'); // true
env.isBound('b'); // false
env.isBound('c'); // false

env.isAlias('a', 'b'); // false
env.isAlias('b', 'c'); // true
env.isAlias('c', 'a'); // false

env.bindVal('b', 2);

env.isBound('a'); // true
env.isBound('b'); // true
env.isBound('c'); // true

env.get('a');     // 1
env.get('b');     // 2
env.get('c');     // 2

// drop a generation frame
env.pop();

env.isBound('a'); // true
env.isBound('b'); // false
env.isBound('c'); // false
```

# Class: `Env`

This class defines objects with the following properties:

* `depth` &mdash; an integer value of the depth, which is the current generation number. The initial value is 0.
* `variables` &mdash; an object with `null` prototype, which is used to keep track of variables, which are defined by strings or symbols. Initially, this dictionary is empty.
* `values` &mdash; an object with `null` prototype, which is used to keep track of values corresponding to variables. Any type of value can be used. Initially, this dictionary is empty.

Usually `variables` and `values` are not accessed directly. `depth` can be used with the `revert(depth)` method described below.

The class defines the following methods:

## `constructor()`

The constructor takes no arguments. It initializes an empty environment object as described above.

## `push()`

This method advances `depth` by 1 and returns nothing. Computationally it is very cheap. Usually, it is used with `pop()` and `revert(depth)` described below.

## `pop()`

This method reduces `depths` by 1 and returns nothing. Computationally it is inexpensive.

It will throw an error if `depth` becomes negative.
