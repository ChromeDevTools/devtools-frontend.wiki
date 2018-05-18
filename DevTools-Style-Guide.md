### Allowed Javascript Features

* async / await
  * preferred over Promises or generators.
* classes
* for..of loops in non-performance-critical code
* arrow functions: OK for one-two-liners, but avoid using for multi-liners
* builtin functions like Array.map, Array.filter, etc.
* template strings
* Map, Set data structures
* Symbols
* object destructuring (non-nested case: `var {foo, bar} = result`)
* spread operator
* relying on named functions to hoist, e.g.
`{`
  `update();`
  `function update() {...}`
`}`


### Not Allowed

* const and let
* ES modules
* object destructuring (nested case: `var {foo: bar: {baz}} = result`)
* array destructuring
* default parameter values
* object property shorthand 
* getter & setter (still exists in codebase, but discouraged)


### Not sure
> Can someone slot these ones in the correct bucket?
* rest parameter