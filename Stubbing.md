[<img src="https://lh6.googleusercontent.com/dySPoeWO0QGTO66fC6hdpIJoQRQA8sgXzrc-k1ZNcVHvLAkRtFC--VxXbJ1K8JWgEu3t2Uok4OqjVWpi_ldzm7WAHX-nUTpQPVIMvVT-9ULVHz3kFmnZAewwcpVFlKtMpv0gCwS5=s0" width="450"/>](source)

To stub a function or a constant in a file, you can use the [rewire](https://www.npmjs.com/package/rewire) package in place of require for the file being tested, and then you can use the generated `__set__` method to test it.

The stubbed function or constant could be locally defined or imported.

# Steps
1. Include [rewire](https://www.npmjs.com/package/rewire) 
```
const rewire = require('rewire')
```

***

2. Define a fake version of the function.
```
const $FUNC$Fake = ()=> {
	// replacement code here...
}
```

***

3. Import the file to test using rewire.

***

4. Set the function to its fake version.

***

5. Test normally.


# Sample

Given this source file `x.js`:
```
const uuid = require('uuid')

const x = (input) => {
  return `${input}-${uuid.v4()}`
}
exports.x = x
```

Here's a test that applies these steps:
```
import test from 'ava'
const rewire = require('rewire') // 1: include rewire

const v4Fake = () => { // 2: define a fake version
  return 'random123ABC'
}

const x = rewire('../src/x') // 3: import the file to test using rewire

updateJsonForType.__set__('uuid', {  // 4: set the function to its fake version
  v4: v4Fake
})

const expected = 'foo-random123ABC'

test('x', t => { // 5: test normally
  const result = x.x('foo')
  t.like(result, expected)
})
```

# Notes
* The `stub` and `learn-stub` snippets help to implement this recipe in the [ava-recipes](https://marketplace.visualstudio.com/items?itemName=YisroelYakovson.ava-recipes) [VS Code](https://code.visualstudio.com/) extension for an imported function.
* For a private function, use `stub-private` and `learn-stub-private`.