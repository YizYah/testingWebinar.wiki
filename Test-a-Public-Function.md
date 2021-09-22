# Steps
1. Create test file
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

5.  Add calls and assertions inside function e.g.
```
const result = func(a)
t.is(result, x);
```

# Notes
* Snippet: `test/result-is`

