![stub-private](https://lh3.googleusercontent.com/fM2gMdMAbzuwbuTuP6YrazO4Pw-E6q0YXgsLfTJblhsEkjRtMCR5nr_stO-Tj-Do6Xq9UzswCaTi3OPfzRUB0IJygYvgVsueDYG2Lg5TE5eMhtXri3ave4x-UmBkvZcpnvsvP9hoCwIrPLmpiQ5q5zfcfP3ZhcCrOtNxVM1lxaIJgvu4e_RsbOtZ8nH907_w4BylfTEZm-ieoHAVI7ncMbY4PvHibBLsAxdSOfvXnnpMHgRRwTd6SgyKyrRSn7pFda4NeccFLDZxODA_nYhgVqQA74Fvt07_ponGwrY_s7IaZ5rNPf2vxYZ4VdEh8ucAaSriTuBMehF39ezpcJHJIbNjREg9cwPxiT76Ot-no3qFL_LzlA_reC2ZwEB-6R9Mgbe6VVnDp8LnhH0HDT4kkhc85pI-m5pSuCp_Pmc74rHLsTzD8ytRkqjBBb8YLPSEARyapW5RcUSzgL5Pek6TjLoA8T3yHUA-Z6LKV0MQVnPtsTlIdlVwbZ6qhxktdckbJ2gzGeuX2UZAEWMg_FeSzkWAVQhA8WR7G7iTG8WrgWRzMPndp6hIj2n1geEsItxfyDBngqO2UBTGMDtU1yQQGx82EVTv4x0mPV0jq8dRUHbZQEHlgFHs11Gzk4kcbS1_H36x0h__S9ePEECBv0jfhIfQcH4RPgpNwhoO-q1OpX-v62ik_hKt8TfFrXFLdOks5cn-0Ffioqn_uQ4L54-vNhI=w569-h224-no?authuser=0)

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
