# Steps
1. Assign a variable to `t.throws()*`
```
const error = t.throws(() => {
fn();
})
```

***

2. Create a test
```
t.regex(error.message, /$regex$/);
```

# Notes
* Note the async version of (a):
```
const error = await t.throwsAsync(
async () => {
await fn();
})
```
* Snippet: `throws-assert`
