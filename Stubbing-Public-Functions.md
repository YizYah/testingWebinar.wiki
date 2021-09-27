[<img src="https://lh5.googleusercontent.com/fIOMH29FooGgLMJZ7Zr0zCAgK5nLPv1ecaZZj32-2sigLwQQZKOAChg2Auw8rDvVxvDn2T198z74W3btLZQ3sXURTxMm5kIHwNlp8avlwtbLkGgE6BuAn4qDeyB9aUCt7hLkDNkq=s0" width="450"/>](stub-public)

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
* The `stub` and `learn-stub` snippets help to implement this recipe in the [ava-recipes](https://marketplace.visualstudio.com/items?itemName=YisroelYakovson.ava-recipes) [VS Code](https://code.visualstudio.com/) extension.
* There are cases where stubbing this way won't work.  For instance, using `uuid` and stubbing `v4` won't work, because `v4` is not a typical method.