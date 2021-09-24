![test-a-private-function](https://lh3.googleusercontent.com/1_lalx1bTS_ONXon2AF_yEAeiQVOqyiBBCuEcbETUbCy6oLWnasTUWfg-Gl5l2FplraRHWTD78WNclQ8R3s22-RgF-NKb6B3qLYr8_as2oxpgtHxQg6hMvzVu5gQ-5_LrqN-H2J1MgZa80IZWtOc-kNiV0oBeAwrROaVy8F3--iUt3q3GWOZZg68jE9g4RMAmq1SIDyYhb2jduMx29pg880j0IhT5dRDYlsKhZ_8H3ZsFUBUShNBLd4zIcxTGp5dhSrG09gXMP7tWSx4ZCJNpq3BKFO_yh74Qvb_kVWBZSXUYwgCQ-ZkJ1URDXssK7nzz0cmG1BUm_5_5wrAamdtr1DH8Je9disnb5Juxm4JIyaiMwHYqDAZU5J7nfOQe_GM1s2RkikbC2RACmZ9CzHkemdwgiIrC57UiKr8QPm5ZMkVsFEAUI_rqvp5zmkD038KQTD35NDuLEg5a5W_YbSaJlm6lpRvZcya9OidatSD-nQ9cjyyzIEVJ0-UuGMzHKqAfqGSVJ7XFE5UuX5M_cvv00ZEad_bc08BE0tG8trjzjlHmH7RIR2Strx7wNsuzOE9zIk7ejoWcgToN8tatGyZ9pbAh9AXD0tkr9W8AsuQ9opBK0ckTglxSVi1sd8adRVwJUzv_pycGm0teXBAHZ90v1MHWqItpUU4QP_cYoXpngArttoQNUO-_F1JdU0ux-GBO9k7kxBRDesrM132nuJz-5Y=w569-h224-no?authuser=0)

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
