### Allowed Javascript Features

* const, let
* async / await
  * preferred over Promises or generators.
* classes
* for..of loops in non-performance-critical code
* arrow functions: OK for short functions
* builtin functions like Array.map, Array.filter, etc.
* template strings
* Map, Set data structures
* Symbols
* object destructuring (non-nested case: `var {foo, bar} = result`)
* object property shorthand (`var a = {foo, bar}`)
* spread/rest operator
* default parameter values
* relying on named functions to hoist, e.g.
`{`
  `update();`
  `function update() {...}`
`}`
* array/object destructuring


### Not Allowed

* ES modules
* object property shorthand 
* getter & setter (still exists in codebase, but discouraged)


### General patch guidelines

* The patch title should be unique and clear
* Patches should do one thing
* Run the code
* Run the tests. For UI changes, it is also good to manually test that your patch works
* UI changes need a screenshot in the description to help reviewers
* Large changes or changes across many files need justification for the added complexity
  * How much benefit is there for users?
  * What is the maintenance cost?
  * Is this fixing a root issue, or a symptom?
* In general, reviews are faster when a patch is readable and small (<100 LOC excluding tests)
* Prefer open, transparent communication; when a discussion is settled offline, please take a note of it in the code review with a comment


### Coding guidelines

* Check for layering violations
* Remove unused additions, unless a followup CL is mentioned, which uses it
* Scope logic to where it's needed
* Prefer early 'return' statements instead of wrapping blocks with an 'if'
* Use private methods, prefixed with '_' when possible
* JSDoc empty collections (Arrays, Maps, Sets) when it makes code more readable
* Avoid using native JS Objects as maps with string-keys
* Copyright all new files
* If touching a user-visible string, wrap it in ls\`\`, and convert instances of Common.UIString > ls\`\`
