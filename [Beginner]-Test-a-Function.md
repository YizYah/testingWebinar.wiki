# Steps

1. On your directory in VS Code, create `New File` under `test` and make sure the file name ends with `.test.ts` so it matches the formula on `package.json` below:
```
test/**/<name>.test.ts
```
![step 1](https://lh3.googleusercontent.com/JlbqzmtBZ_gvUCngnCW-Dj-AOSR--U-qnl0SgbnPkYfCHSk0KB17AWKT6IdVLFZTOf9Cc5-aqVfTSbyyY1RzQdcKqPQHg0ORBaZnHnq-2aMwVBcXenesgSbdpRWwROV4Y7ZL0WeM)

***

2. Use the snippet `learn-new-normal-test-file`. This imports the test runner `ava` and the test modules if you have them. Create the test by filling out the fields on the `learn-new-normal-test-file` snippet.

```
test('description', t => {
})
```

![step 2 a](https://lh6.googleusercontent.com/wJjm-NEUUp-o4BrwB3vtwHEOqSBQ9Rthcd6XGJ3nZGa0RhNAPVQHeN8JRyayqLSOIgXfzNuAqCqMc6eDtkwaQ0ebLLTrHii9md9ZVi21VhpjM0fUDZx_tMBamkI2G_cAr4dm_A5A)

![step 2 b](https://lh3.googleusercontent.com/V7pbJ3Oa-Fb2LGsWqgpiAHhE-b4TWnWENKIIx67pYDuU9uL0zNO9Ftrt1F_VUOHlbhw8jEnxCS6dZB-74z7aYINUo7ARh77HxoR46n3vEyfPhJnz3nbmaXFha8mY0BlqQb0-qM95)

***

3. Define your test by creating a function. Use the `function` snippet.
```
function name(params:type) {
    
}
```
![step 3](https://lh6.googleusercontent.com/N7Etz3UKC78zbuaqjXBJAH3n1rZowt5uflF3FES-kJdVs7PFWDJHv98h4T1VmEDKBjNgCcxspUhyvIzKrmkW8z217_1vTQ20QokOlCnU_ImyYDQNISL1qUxhzSx6ysIb0DTmnGYv)

***

4.  Run the test by typing `npm test` on the terminal.
```
const result = func(a)
t.is(result, x);
```
✔️ If it passes then you're good to go.

***
5. Move the `function` to a new file by refactoring it. Highlight the `function` ➡️ right-click ➡️ `Refactor` ➡️ `Move to a new file`. Move that new file under `src`.

✔️ Notice that the test will still pass even if you move it.



# Notes
* Any time you have an npm script, you can put in `npm test -- -w` to launch a watch flag. This will allow `ava` to keep on running and continuously test whenever there are new changes.


