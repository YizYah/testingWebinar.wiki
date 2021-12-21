# Steps

1. Open a terminal. `cd` into a directory/folder wherein you'd like to keep your projects and define `NAME`. 
```
cd $TUT
NAME=sample
```
:heavy_check_mark: In this case, `sample` will be our directory name.

![step 1](https://lh4.googleusercontent.com/ycat3VKko3w0hhs9sGYoIIlE3URoJBLlVKgQ75ZXNVah7oxFlXfL5YHPLOF84lfQsBgaGWwLgIGofTDoELXGPYb1qcIHQWN936jKhZCD9gVoNCUMJBEOUcqNUe2Le1__9yOlQ8rt)

***


2. Initiate project in the directory.
```
mkdir $NAME
cd $NAME
npm init -y
npm init ava
npm i -D  typescript ts-node
mkdir src
mkdir test
```
:heavy_check_mark: This creates the directory sample and moves into it. Then it initializes the node package manager, sets up [AVA](https://www.npmjs.com/package/ava), and the language [Typescript](https://www.typescriptlang.org/). Lastly, it creates two empty directories `src` and `test` for all of our code.

![step 2](https://lh4.googleusercontent.com/XWihtKS-eazNWm7a2SWn52_FB2AStSs8HoACY9NpIA6NzzZYHaDCt5jaUY-1Hkv18BKwcdx9Ckte9bPJQfTFplTW3NDZWLtRdquKvBlB9P-tuyGi6vsbh7uqvpBvkis__yYMjRjH)

***

3. Once done, open up Visual Studio Code. 
```
code .
```
:heavy_check_mark: This will launch VS Code with the `sample` file as defined in Step 1. 

![step 3 a](https://lh3.googleusercontent.com/usuEIwH40EdRQodNm7GLJTyPZMgfkOt3YIownQwXhMVWeqbcGF9w6eDmHFSCxs-sh0jIHe7MeDVL4Hbz-uvCNPPJ0HLSp1NFdDVVs6ICfJDrA0uNYsxZN1urKcjzhHn1CVladWF-)

![step 3 b](https://lh5.googleusercontent.com/rA91X18_1mq3Fnh6C2wN3w57JhlbJ_P5gCbnkSAS_gN3OVmjBLgZKzyIQaQGa0_SY3Txfw2KnKvbvfP3XynEjZmROdoUj3mimnLRD0XU3lwaJ8Yk4QJ6HsaZ3OrRsCktd-NjWBTk)

***


4. Add test runner config ([AVA](https://www.npmjs.com/package/ava) settings in `package.json`). You can also simply type in `ava` which will automatically show an option to fill in the snippets you need if you already have `ava-recipes` installed.
```
"ava": {
 "files": [
 "test/**/*.test.ts"
 ],
 "extensions": [
 "ts"
 ],
 "require": [
 "ts-node/register"
 ]
},
```
[<img src="https://lh4.googleusercontent.com/rGBRgLGT0DTn15BgrV76rSsSrTRs5lhDNiB9RRger6HSYU1_ej-oGY3lnJplRSK7LNlFRXEkaJcdmMXWVV9MEvJPEPqXTXD3kUijsajST-Jav8wU2H0TSXKy_y91USwOpEZSe12n" width="500"/>](step4a)

:heavy_check_mark: Go to **extensions** on VS Code and look for `ava-recipes` and `ava-launch` then install them. The former will allow you to easily add snippets by typing the keywords. It automatically fills in the code that you need. The latter is for debugging and running single AVA tests easily using multiple npm scripts. You will need it later.

![step4b](https://lh3.googleusercontent.com/TMQkVLXtLV7FWs6HcaUwLtAhQZxDrV8lat4aK7nhMlRbugcC65o8aAgSFqvnrf6tMhT4YIfJjpPrvk0wXh72b5k6Z5x6jwC8sCnf-4DSW9AY5A795jb6DDzawYEM4yjUqrv0LxLA)

***

5. Open a bash terminal within VS Code to add the language config files.
```
TS_CONFIG=https://raw.githubusercontent.com/YizYah/testingWebinar/main/tsconfig.json
wget $TS_CONFIG -O tsconfig.json

INT_CONFIG=https://raw.githubusercontent.com/YizYah/testingWebinar/main/int-tests.config.cjs
wget $INT_CONFIG -O int-tests.config.cjs

GIT_IGNORE=https://raw.githubusercontent.com/YizYah/testingWebinar/main/.gitignore
wget $GIT_IGNORE -O .gitignore
```
:heavy_check_mark: The following files will show up: `tsconfig.json` `.gitignore` `int-tests.config.cjs`

# Notes 
* Prerequisite: [node](http://nodejs.org/en) should be installed
