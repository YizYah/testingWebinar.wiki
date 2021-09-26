![stub-private](https://lh3.googleusercontent.com/DQOBQyQxiRRW4P1Z9HnSyiNF4BTZADXiEGh7fQRLhAw7HPHLolXdgQJ3Udixw-bKBt3OJnOwO46CYYbgiv8PKk8eI194uOK7McMER64ydrOKsVkF-aZ8LO3-b-eBWt1C1nYF1XBLwHjeSuGBGRiTZetoazU2U6LKZFgz_ypnsCPShZQY9i8g_qQqdSIdUKac923okB9lmMHVhX46-10292GcCtFy56FHrHw_OvoQeZoZIF75R7VygW1jgZCDcswSIfcXDrHDBII9KXS2HFtMvpTCKrvPSv2P2j3xhiYDwRHMwfnIX4g5gt_mBrI9VzrgVa0XrDEYj9kUTTU0l44nzFRiwtoONhJOSzgvtSgL-R8rhzfQWOFKGIeM83rhwaxR2P1s5lC2UIqnYniZ6aBhRGl8pB4jqH36v5g4iktLaMp3vFUtN5L4ZLFPdZ7aFe7wwXuj8SIJil9aqiVABCBKKyiNVenOiySltkrmd94nol8VOUgtYxnionGEe80vgbrjLKex8tjPcXAipF1zWlnzXJKmHg8XbntAnkKJDGxobzeNaovAuXBsX-ZYD6T812H7sIzax0pDOyJSylqwn9R0GRRLiAxNkHSoNJroBeu7cOEXrBalXPUFuA9IriVn7YgDZzVTEfbAGaxGHzaKfhK_W0P8ZH1TNt8MdhHsNhVuSzzm9wubGh0HM_71IXorNbfbVpdGGYAXzeI0Bejq_1Nb_OQ=w569-h224-no?authuser=0)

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
