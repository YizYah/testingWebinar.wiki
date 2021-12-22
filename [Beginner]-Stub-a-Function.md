To stub a function or a constant in a file, you can use the [proxyquire](https://www.npmjs.com/package/proxyquire) package in place of _require_ for the file being tested, and then you can use the generated `__set__` method to test it.

The stubbed function or constant could be locally defined or imported.

# Steps

1. Include [proxyquire](https://www.npmjs.com/package/proxyquire)
```
const proxyquire = require('proxyquire')
```
![step1](https://lh5.googleusercontent.com/CocNjh4cjSJ567RrD_R0BsDPYDyjL67IuTKEfMyhDhvmRrOx_jb-LyTWDDUm2qtXVYXC58BakmMQyb1p7jImdHX-tPcqZNEkLwClufkatdE3gBWyLK9gQQ7Zyn-8uYkX5fp8eEVQ)
***

2. Define a fake version of the function.
```
const slowFake = ()=> {
    return “abc123”
}

```
![](https://lh4.googleusercontent.com/jyjr1jfjabSCTMN_arfj2oY1OarRDP5UxmokjczaKbDDcz1cugOHNYOVPs_I_gWr3CWzEPEYljZtuf5m8q2R9XosmnVerkvgFl_SU6K87GnpO9to2XWVqKaYY6vUZCsUCypVjvIQ)


***


3. Import the file to test using proxyquire.

```
const xModule = proxyquire('../src/x', { 
   'slowMod': {
```

4. Set the function to its fake version.

```
slow: slowFake
   }
});

const {x} = xModule
```

![](https://lh6.googleusercontent.com/ajysnvDhU9k6qT3VFe5UUgEn7Yz3Z5OttaP_ODCZ2vchRAEH4loDfBEoVZFPNiGCmRD5gtv3gtwWb0JWA51XDQk_mrdSZEabOLC2vauFt43bcUeQHO7aCUsE-n9Ww_xJY-npcExW)


***

5. Test normally.
```
test('x, async t => {
   const result = await x()
   t.is(result, “abc123”);
```
![](https://lh4.googleusercontent.com/xuVsDK0Jmkj4aBqrgEbySX3CYf1HbNb3ShDUS9RChQkYKY5O7nlCyD3R40FlfZSysNA1OP4qbaQmMjNS7CRJbsUND70J9I0rZnRbNgPywH-Il7ZX8mZmTyngp4ClpiB5190-CJeq)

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