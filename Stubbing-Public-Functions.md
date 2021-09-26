![stub-public](https://lh3.googleusercontent.com/kb0bpsK72jvYv_UnucXy9R4s5-tU7c2I6v2Fpahc_fgHQEMZNqP19wAlzu1Z2ppUNm7GTL5ycmlNMxTidPeoJrbi00IYyAmyweg_563gp12EzXn7YJMCti6j4zO4lKWX4IqzOS-LodLpip08Rcpmd48WE3Sx4P1RSaZ0vexPOYN-zaAuAp5WX2EucVt7G5tk4CJKyaB0znKW3zlm1L8vS3jyheeVKcKBN9027ZGk5Xa5XzdNMBG8-3wT6hVPQGAen-PqLUBcQaSuMR4gJ7RqU9TuOSgXOeDqo4ayfmTj_Xb-cQYAoK9DqQEnkc5IN1r6o7O2fyl_ZtD4j-rhyEOn_Bgh5Cv9ozDL1xdZaVLFGjTAjUwgDhWtpiTKmhODIq0DD99_ypX8HyoU39FU0-G_NZVRMCk2FNFDGtW47y73NJvkCq8NrUf3n3FztSJAuCKQCwWerg_K3YjaurLahyaulJ4r0LoKIXYufF75e6cYxG6PwrOQAyb4xrhp8WCr0y7y-HEFqAsxrFGNcyuF0qdosHXi7A2-L0Vbl6VNdVpkxiZTVyhlsPEQ6k8j9N9__1e2tKrtqHo23UOu0g4ZMjDAWPYDGh-QKMBJ9m9U5TH8551fRjZAh6Ug4wyY15T9jRATLYyef7-ftPsTKO_L-NoSxfCsvgptLE4lvao5hUL1RBrCGVbMMBl9S0rDGMTG9BtXUJRnle7aJ5vdC-Z5ZaXkG9w=w569-h224-no?authuser=0)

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