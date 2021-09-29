To stub a function or a constant in a file, you can use the rewire package in place of require for the file being tested, and then you can use the generated `__set__` method to test it.

The stubbed function or constant could be locally defined or imported.

# Steps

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
const rewire = require('rewire')

const v4Fake = () => {
  return 'random123ABC'
}

const x = rewire('../src/x')

updateJsonForType.__set__('uuid', {
  v4: v4Fake
})

const expected = 'foo-random123ABC'

test('x', t => {
  const result = x.x('foo')
  t.like(result, expected)
})
```