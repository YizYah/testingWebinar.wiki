[<img src="https://lh4.googleusercontent.com/fGUi1gPa4-p6gbk4B9T9nMkvuELYngwWzuCUpl5EUd9kn1_mauNxKWkeSPDeIkQ44Wpl6bqEuKz_9rk06WliqKXrWtAOnYChKpL7WCBVmP60cZH-nkgAToQzbzKG7JalIa3wp_js=s0" width="450"/>](source)

To stub a function or a constant in a file, you can use the [proxyquire](https://www.npmjs.com/package/proxyquire) package in place of _require_ for the file being tested, and then you can use the generated `__set__` method to test it.

The stubbed function or constant could be locally defined or imported.

# Steps
1. Include [proxyquire](https://www.npmjs.com/package/proxyquire)
```
const proxyquire = require('proxyquire')
```

***

2. Define a fake version of the function.
```
const slowFake = ()=> {
    return “abc123”
}

```

***

3. Import the file to test using proxyquire.

```
const xModule = proxyquire('../src/x', { 
   'slowMod': {
```

***

4. Set the function to its fake version.

```
slow: slowFake
   }
});

const {x} = xModule
```

***

5. Test normally.
```
test('x, async t => {
   const result = await x()
   t.is(result, “abc123”);
```


# Sample

Given this source file `x.js`:
```
const {slow} = require('slowMod')

async function x (input) {
  return slow(input)
}

```

Here's a test that applies these steps:
```
const proxyquire = require('proxyquire') // 

const slowFake = ()=> { 
    return “abc123”
}

const xModule = proxyquire('../src/x', {  
   'slowMod': {
       slow: slowFake 
   }
});

const {x} = xModule


test('x, async t => {
   const result = await x()
   t.is(result, “abc123”);


```

# Notes
* The `stub` and `learn-stub` snippets help to implement this recipe in the [ava-recipes](https://marketplace.visualstudio.com/items?itemName=YisroelYakovson.ava-recipes) [VS Code](https://code.visualstudio.com/) extension for an imported function.