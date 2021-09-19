# Steps
1. Include rewire + require module
2. Create fake function
3. Assign stub
4. Run tests
5. Restore module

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

