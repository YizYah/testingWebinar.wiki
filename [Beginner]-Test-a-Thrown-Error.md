# Steps

1. On the editor for your `.test.ts` file, use the snippet `learn-throws-expect` to assign `error` as a variable. 
```
const error = t.throws(() => {
fn();
})
```
✔️ This uses the `ava` `throws` command which rather than throwing an `error`, it returns the value of that error.

***

2. Use regex to make assertions on `error`
```
t.regex(error.message, /$regex$/);
```

***

3. Go back to your `.ts` file to set it up to return an error. Use the `throw` snippet.
```
throw new Error("");
```

# Notes
* Note the async version of Step 1:
```
const error = await t.throwsAsync(
async () => {
await fn();
})
```
