![stub-private](https://lh6.googleusercontent.com/ja_Wa0YWf_i4F1EOGjQ1TaI-0iyYLGeUfG4Yd74HwM1PUEKf4MOT8UayApSl14XNAVjAnDK3sfghfwOIcqZGluEsjVirtO9KvptopzHprZ1Zunu0uu5SX0BqL9TRxT9kYRfnCc8M=s0)

# Steps
1. Include [rewire](https://www.npmjs.com/package/rewire) and require the module
```
const rewire = require('rewire')
let $MODULE$ = rewire('$PATH’)
```

***

2. Create a stub for the function
```
const $FUNC$Fake = ()=> {
	// replacement code here...
}
```

***

3. Typically in a `beforeEach`, assign the stub to the private function with __set__
```
const revert = $MODULE$.__set__('$FUNC$', $FUNC$Fake )
```

***

4. Run tests

***

5. Restore module
```
revert()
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
// stub b()
const rewire = require('rewire');
const sample = rewire('../src/sample') [1]
const stub = () => 5 [2]
sample.__set__('b', stub) [3]

// test a() [4] 
const {a} = sample
const result = a(1) 
t.is(result, 10)
```

# Notes
* Snippet: `stub-private`
