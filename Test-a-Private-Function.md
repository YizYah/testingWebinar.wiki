![test-a-private-function](https://lh3.googleusercontent.com/PVe1aJCY-VxceOY-iXRBtClxCGOtLmN7thFw0uFntUcorjbxpsSdXbVq9eWWGSwRwfeGWGv3_L4jAIXWE55YzG_i9f66RPMEJzoGkKfWxZoO6cVEfDk_Op4kjBKUJZXXjMULFXRfWJWPsUdsLSsKBiNCt6SAlscLXaeUHL0vpHyijMX3ia61DeAicDerNUIUksLO-pzMQLN94k_xuVv9076V6pDZjawzOh32ocCWU5vOQcffPuj5rHpVhHm4PKokqH8LjW6zHW9OShKmJpaYPfSS3rPb0JjfLRzVgZ6B58U2Qwkn6peRfel625EW2gM22kirXtkF79R6PHNWXnipf0Bbd4aaGSBbV5-e848tMijJW9KM335hcKH7oDnCVwq9pVTMiHVOdweJt4BgEwaKD7q7db7BuUEDEi9JtxCq7EE1TmMRW6Mjey3hJjV2SAcSHZf_8AHl0N1INFjWKSZmiVqhR28tITXTpnbQ4Ow2ZbNwljZpwnpaUWvRZD8par7Spr4J0uRXL1n1CP1xamL7fv2A4IFOkRhzBCbkaNH1hgIR1BRHnUtn2EHz6cQ3uMiEY4wRfHvUuyUmD-Krf3zgVs9N4xOFzmtMlYHvAqPzboVhwB4ExG1hTJrvPo124cXeMwVmaGtS_68F-G3q2BMbfWstah-1DlVnLUlQBA1wPuIGxLwsaki9g2B-B4MnhtV4pVG2zhY_E_dtp361I78hgTk=w507-h200-no?authuser=0)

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
