![stub-public](https://lh6.googleusercontent.com/z0pTxX0iILo_PpMv7QIRcWQNPRykAZpkWQzcpEAXZvhL4f8SIGNmJEoZgIqzSyJiQDUc_Nx4aFMtL01RnWZuim2kF04w6rXqyFKMo4faKJH_891iAFKQVtkw4C6fPYCyB3SvBnu2=s0)

# Steps 
1. Declare the sandbox, module and fake function
```
const sinon = require('sinon')
let sandbox = sinon.createSandbox()

const $MODULE$ = require(‘$PATH$’)
const $FUNC$Fake = ()=> {
	// replacement code here...
}
```

***

2. Declare the stub [possibly in `beforeEach`]
```
const newStub = sandbox.stub(
    $MODULE$, ’$FUNC$’
).callsFake($FUNC$Fake) 
```

***

3. Run test(s) on a function that calls 

***

4. Reset sandbox [possibly in `afterEach`]
```
sandbox.restore()
```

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
* Snippet: `stub`
* The `stub` and `learn-stub` snippets help to implement this recipe in the [ava-recipes](https://marketplace.visualstudio.com/items?itemName=YisroelYakovson.ava-recipes) VS Code extension.
* There are cases where stubbing this way won't work.  For instance, using `uuid` and stubbing `v4` won't work, because `v4` is not a typical method.