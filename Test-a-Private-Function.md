![test-a-private-function](https://lh4.googleusercontent.com/YlrgRIrdtQ0EVJBhfm64CW4IWup2L18d-hHj_PvDX2tKsN_xQNgp2RgSTTKljCA4L6RZ7_kAP3aTkDq4610kZynvm5j8pMj_B7Q6XkwysX2xtLZPFsh_O4VQFXM8hU3EjycFPhtO=s0)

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
