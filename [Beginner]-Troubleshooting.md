If you do not know why a test is failing, *never* just stare at it trying to figure out why.  That's where you lose the most time.  Instead, follow these concrete steps.

If, at the end, you still don't have an answer, the final step will be to "**punt**" it to us for some feedback.  But usually, you will probably figure out the problem before then.

Trivia: "**punt**" is a term that we borrowed from American football. It means _"to get rid of it; to kick the ball away"_ and that's exactly what we're going for when it comes to punting code. It's passing the code to someone else so they can help you.

# Steps

1. **Run in Debugger**: Make sure you have the `ava-launch` extension installed.

![debugtest](https://lh6.googleusercontent.com/CtfrNRUYTio5epUb6jEkVsTHHGActIUoBGV4m9KZ7Bfd1w52KCBg_LoNI8awZh9VyeROuOMV3RVJaeWoKaSEabRtiGEXfYdS4QdwLavttk_XbDt-Ojdzy8OFtUBSBgO1ySFT8oQp)

2. **Create scratch test**: Copy your test into a scratch version.

3. **Refactor**: Modify your code until you have a minimal failing function.  You can do so quickly by extracting a dependent function that simply performs the failing step and that is called by your main function.

3. **Single file**: Replace your import of the function in the scratch test with the actual function code and any of its dependencies.  
   * If you were using rewire, replace any dependency with its rewired version.
   * Otherwise, copy over the definitions for any dependent functions.

4. **Minimize**: Remove any code not relevant to the failure to make a minimized file.

5. **Debug again**

5. **Punt!**:  Submit the minimized file to the [**punt** channel on Discord](https://discord.com/invite/rNz9HfQWYD) and move on.  You can replace `test(...)` with `test.skip(...)` to disable that test until you get an answer.  Alternatively, you can try posting in a [public forum such as StackOverflow](https://stackoverflow.com/). If you've done the above steps correctly, you should have a nice minimal sample to include when you ask.

[<img src="https://lh5.googleusercontent.com/03iqzs49fjzS1ZeVLw_JmfX6xbcaH6luu4Eqi2_k-pDMSyQB9RmPfKFT-jQ6HMJuguF_s23JWl5jmKWpNR2r9Edt5BQ4uRsCM8GFpLSJApoZg7HQb0qwwf5Cq9JCF4wRzq7VaE_n" width="700"/>](punt)

# Sample
```
import test from 'ava'

test('promptForCalc', async t => {
    const first = "O"
    const result = +first
    t.is(result, 0)
})
```