[<img src="https://lh3.googleusercontent.com/tUYIObMeV5MIhs96zibo0bSXObGWXfzllwQftLOZqpiGi6WlVKTh_gcPniyd1HJJGfpXSdE29uIu6MkgskNbGMBUixTOu53lMCmhYoAgDplTbnLX5UfsRINaxwbI8uBnJfbGLsDp=s0" width="450"/>](test-thrown)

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
