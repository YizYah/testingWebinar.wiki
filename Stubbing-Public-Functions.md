# Steps 
1. Declare sandbox 
2. Require module
3. Define fake function
4. Declare stub
5. Test
6. Restore sandbox

# Sample
Given this source code:
```
const {slowFunction} = require(‘someModule’)

export async function a(x) {
   x = await slowFunction()
}
```
Here's a test applying this recipe:
```
// stub slowFunction
const sinon = require('sinon');
let sandbox = sinon.createSandbox() // [1]

// [2]
const someModule = require('someModule'); 
const fake = ()=> 'abc123' // [3]

sandbox.stub(someModule, 'slowFunction')
   .callsFake(fake) // [4]

// test using the stub // [5]
const result = a(1)
t.is(result, expected)

sandbox.restore()  // [6]
```

# Notes
1. The `stub` and `learn-stub` snippets help to implement this recipe in the `ava-recipes` VS Code extension.
2. There are cases where stubbing this way won't work.  For instance, using `uuid` and stubbing `v4` won't work, because `v4` is not a typical method.