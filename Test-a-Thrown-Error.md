![test-a-thrown-error](https://lh3.googleusercontent.com/VxDjVyeXay0d4uvqzLW8bF4YIdurAyoXDBQmMvfDe9cX6qIGn_Uuj8Zzawvk4JHCOnrfK2O8qbT3y-vUTbPPETNzboGErizH_Jc5prIeWAd6kUISo0FH1d_jscs6icGfk1wEzJ4PJMDIrJAoI3gCV1j06v8jI_SLnKiPapek4a7PkzEFlInoI91fjYuE6VwaXKwgcPqjK38Et0I44Z5YyQJDsY3fbTPSG7_oLNLeTIpD6sJtVWrNe_hZcsfy3lLf8sqb26B3QgtCOXou2MNdXZeLnI5Rdb0sN669jfZdA2zOMZv2Dv54-UkaGXT8B9meCfakdWBJQdO65A2J6L_nr1r_RG0Ar4Gq9BpLhtAZlCVeiaDjokMwUZpba-qrRiT4UQixTfZrxzNKO3tMEK-vCqN5wkhj808APPUr7sR4gbH5DO8exvH1w9obwV9IPKsaStEEEwrVF24gND2SvOZPBZt1qtPGdkUwIynsDb3vBunz-_25xWHuYiXAFF8N5ZlKe_PWVAlxe4vfjbHPnVWEfBQZBTZCeqW_gg42TflINXq4Z0nkM-VD33Y_8t9NBCjydTx_KSpgCWI5BNW40twf9sHDT2VEFhN8UtDK_wtyRUCE7kdsMFQyzDwLm5n69MHcySckJAuUZv63cvRYue18Rdt8-WgYCzcwHiuBiBszLh1BecxGfWXG2J8lP3lLj4Ucsr2bUy42-FqDdoFiwiTSW9c=w569-h224-no?authuser=0)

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
