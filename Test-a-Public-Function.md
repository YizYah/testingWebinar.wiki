![test-a-public-function](https://lh3.googleusercontent.com/blqCM3UeMHfCbNElCLaCQWRXB7ki6tsJBI5yVf9CwOjqdkAUkXEOLDpyWx_xokSxbGRqnSxK1EcTgzkQRWxiXwoWP9--vziF-AiIZ1VEazwVX2ZL2R8DnTz-qERSnjW9ypjMNfh-PPS5v1tc3Hwt7T9cFxp_qyb2A7HaK_9fDQ9s9YR35FEJDoV3eg5yTbgVzTblRnvLmJtLUZQ4w_s7MUirXNFi3zXWdXPP-VbACzLmbILUEo5A3FsrbxwUt_DejEbE5A7FlrLSXbS7EyGrDD7aD7nDBC9G42IMAG17kjB1LS1psjR_5lmYC00Xeap0qIm2o2T9-chacAEWhxGaJQgOFL_6APcP6nqnCk0bk_r0gSBj9mAhhDgsxYmlVXprWWZxXfeQkEfMUxQkeAb_-SGxdBEEEJrJs1tsk98iXwvLX_EhwjET79Xk_BlTbDoinFnvLClf3viQHGHWiqpEZ6T_I8JabK3jHAR0EV2VRgJRbZlIffaU--nEfq-DgJF-iVBWBH-aaR68Ik2yv8DNP-zzH2q9LTaYs8F6nvn3zU-8ewpBw1DY_yONu_CtDuiNAF2SCF_bnehGuF-0s3NGlWo6hVTD5k5WHbGHeYwhKOAOjG6NPBF4GngSMyrks1zOBfAMIlfxLR4JgMR-OYlOKgPI0J5gViJMfNniaw-CuKVXtAPCLGZ_4uKPTeskJ3M1XZImNkWsx1rutvkoe4bBcnI=w569-h224-no?authuser=0)

This is the simplest kind of test to do.

# Steps
1. Create a test file
```
test/**/<name>.test.ts
```

***

2. Import test runner
```
import test from 'ava'
```

***

3. Import modules

***

4. Create test
```
test('description', t => {
})
```

***

5.  Run `result-is`
```
const result = func(a)
t.is(result, x);
```

# Notes
* Snippet: `test/result-is`

