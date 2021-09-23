![test-a-public-function](https://lh4.googleusercontent.com/ERrXXJHndLJrwUCvpSIpsFX-RA4BOsb1omvnntXPFUylceN7nRDY7Db5e2kLoDXRqzxIq8R9dLZYK1oReUOPCVfbF10yJ8hFacZtPWJp74tYvst4rP_jfvpP4nz01V8sjK4AxKJL=s0)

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

