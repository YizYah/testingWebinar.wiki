# Steps

1. On the editor for your `.test.ts` file, use the snippet `learn-throws-expect` to assign `error` as a variable. 
```
const error = t.throws(() => {
fn();
})
```
✔️ This uses the `ava` `throws` command which rather than throwing an `error`, it returns the value of that error.

![step 1 a](https://lh4.googleusercontent.com/NKsJw2W9svaLMaQI51fzfR42abYCO-H8bq7-qhITKnuz91tP-I6etMvNBZwzw1IEmJ4v7K-VNbHok8qIMjmOh_nVKRSdkoYp25369sgk9UjrhKi0UefoWbUF-J0v27hjBBcPQRQc)

![step 1 b](https://lh3.googleusercontent.com/AcfS0STjvzN38tfxJ6rgx9xHSzO6dpeSzOv8TTuQPlOzdtrzpvcqxq0wwks7HYHSTlZwXVdlk4dFUFO_DBMEw3bDGVKQ-G3_toX_Q5NpSZVJJw8Z39GvolAxx87xGZoQbrMKQu6d)

***

2. Use regex to make assertions on `error`
```
t.regex(error.message, /$regex$/);
```
![step 2](https://lh3.googleusercontent.com/2gWuF44_B8RyB5VZqFBtEWEZPblJD-TFzmzYaHYn1f4aJeKGYDSQKaIdGCkQKYLKYzfkdzUT6MitGzlgD6qAiBi5fss7sylbytWEE3NL11exdMXYhS42s-Oa1XQSejOUFVLzJcKr)

***

3. Go back to your `.ts` file to set it up to return an error. Use the `throw` snippet.
```
throw new Error("");
```

![step 3](https://lh5.googleusercontent.com/U9gRZxVe9vSC9o42AIkyWkiNKLqt2sbZDuLJc8n-OLhT8iRBPpuR8DJ1BzHb0AixhO0jfjaRTMr78VauSdjOj_i5Lp9Rx4wLvquG3vT3rsq5G7_3uAqVnp6y_32mgo9Lumne3rjc)

# Notes
* Note the async version of Step 1:
```
const error = await t.throwsAsync(
async () => {
await fn();
})
```
