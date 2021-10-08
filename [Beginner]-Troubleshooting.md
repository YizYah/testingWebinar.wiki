[<img src="https://lh4.googleusercontent.com/q0yVF8-cTeRhZrWJXM-_kec5RKhRhS-2GuzdM_G4wZupt8hAhZeKiJzbYJY7-vLietmxPa_yk8SBVNs1E0hnr-8R6XgPq-wZEkjfnn06EdzOvv_Qz5EPqdMc9PKVtxLgYPkLQbIH=s0" width="450"/>](more-img)

If you do not know why a test is failing, *never* just stare at it trying to figure out why.  That's where you lose the most time.  Instead, follow these concrete steps.

If, at the end, you still don't have an answer, the final step will be to "punt" it to us for some feedback.  But usually, you will probably figure out the problem before then.

# Steps

1. **_Run in Debugger_**

2. **_Create scratch Test_**: Copy your test into a scratch version.

3. **_Refactor_**: Modify your code until you have a minimal failing function.  You can do so quickly by extracting a dependent function that simply performs the failing step and that is called by your main function.

3. **_Single file_**: Replace your import of the function in the scratch test with the actual function code and any of its dependencies.  
   * If you were using rewire, replace any dependency with its rewired version.
   * Otherwise, copy over the definitions for any dependent functions.

4. **_Minimize_**: Remove any code not relevant to the failure to make a minimized file.

5. **_Debug again_**

5. **_Punt!_**:  Submit the minimized file to the [**punt** channel on Discord](https://discord.com/invite/rNz9HfQWYD) and move on.  You can replace `test(...)` with `test.skip(...)` to disable that test until you get an answer.  Alternatively, you can try posting in a [public forum such as StackOverflow](https://stackoverflow.com/). If you've done the above steps correctly, you should have a nice minimal sample to include when you ask.

# Sample
```
import test from 'ava'

test('promptForCalc', async t => {
    const first = "O"
    const result = +first
    t.is(result, 0)
})
```