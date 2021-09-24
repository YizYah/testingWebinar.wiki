![stub-public](https://lh3.googleusercontent.com/NvBXf_5GqH1Te12Jgo8cU9aq0jndi49z_R84hpS9Bv-QsI5iLWASzbm9uOr5ea4jUvsm9lsIQCD457_XOgeTkwd_7ZXhprOQmhwOR3ksEDvRWpI6XoIPPf3u0IgTo_o8uFgdCkhu-2tTOBxJsGHbZhmzUfd5gKKPPvTsdi25lqZCl0vNHd3sUT7mfunhj1LqiIOiouFF2pJRe7cPWG7DxFmzhawTcqbATE0JlbFHiOdrOtGzvzTj0g6tqezbAZJVImKoXy3u8PIPrt1bfb4lN6gvjoXARKK-1AzR3a3C-Ig6M1grrnh0dTE4oWtJor2cFruDLBZHEjUlg4OuBgyx-bwa244eSt7kKzR_vozhmJx1X3106wdSZQMk3s2bo3fcA91y6DSkte1tMwevuPyj1UcxUOd6P9w-NAQWiUiCrcDEcIm1ba8GZ0NeqLkil6aVJh4M-CdJS9NXazc-w9tTH0zio08E4u8qUBM6Is-tPGG235NlaqtQ2eedilOS4Xz4lGBxvSfNe3EvruftfPAOhorlVsgUN1H7AcOnj9xaVsVfoXOkpu0aZaPXHJnYrOo0q_a7NQ-JjH1Y-8zF1WNQEjqNo-xwDmAaix7ipNrR1-2Ms_JEVn1vkK6BcJfleegafq_VJAFs7-OJlrwoTHnNgMTQWs6HgYX-c-W3PE0EttpxHgz7YUz2MXwfuZq2fzPzcGt61ONcb1R0BttcxNuU-zU=w569-h224-no?authuser=0)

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