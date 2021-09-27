[<img src="https://lh5.googleusercontent.com/OLR-eKXwMOyAkO_L9sQsnRPY9GFKbBNv7UTGVx68AsC4wGx-hMhjFUcaEIJWEkXFdBZ7VBBYZqoZbAsfRAZp6wFbqbnOLqRkd5uOjDp_R3AMqugFneskZxGplDvaBotaxuBgYx-2=s0" width="450"/>](test-private)

# Steps
1. Include [rewire](https://www.npmjs.com/package/rewire) and use for module
```
const rewire = require('rewire')
let $MODULE$ = rewire('$PATH$')
```

***

2. Declare a stub for testing
```
const $FUNCTION$Stub =
app.__get__('$FUNCTION$')
```

***

3. Run the stub in a normal test, e.g.
```
const result = $FUNCTION$Stub()
...
```

# Sample
Given this source code:
```
function b(x) {
   return x + 1
}

export function a(x) {
   return b(x) * 2
}
```
Here's a test applying this recipe:
```
// test of a()...
const  sample = require(‘../src/sample’)
const {a} = sample.a
const result = a(1)
t.is(result, 4)

// test of b()...
const rewire = require('rewire');
const sample = rewire('../src/sample') // [1]
const b = sample.__get__('b') // [2] 
const result = b(1) // [3]
t.is(result, 2)
```

# Notes
* Snippet: `test-private`
