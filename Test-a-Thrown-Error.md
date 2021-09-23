![test-a-thrown-error](https://lh6.googleusercontent.com/7wn-t8Pqy2KVVPMRu4xlM-GZk9alo3alOhT8H3hfSseetc3mwhNM9wilOKEcifo2min-BHaLSyAQTR3Et7P07RcZeadTXg9I5KDf0o2jfo42sRZfb4PogUadnIc82mNTJzQVodfv=s0)

# Steps
1. Assign `error` as a variable
```
const error = t.throws(() => {
fn();
})
```

***

2. Make assertions on `error`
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
