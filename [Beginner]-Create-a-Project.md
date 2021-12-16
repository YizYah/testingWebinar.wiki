# Steps

1. Open a terminal. `cd` into a directory/folder wherein you'd like to keep your projects and define `NAME`. 
```
cd $TUT
NAME=sample
```
:heavy_check_mark: In this case, `sample` will be our directory name.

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

***

3. Once done, open up Visual Studio Code. 
```
code .
```
:heavy_check_mark: This will launch VS Code with the `sample` file as defined in Step 1. 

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

:heavy_check_mark: Go to **extensions** on VS Code and look for `ava-recipes` and `ava-launch` then install them. The former will allow you to easily add snippets by typing the keywords. It automatically fills in the information you need. The latter is for debugging and running single AVA tests easily using multiple npm scripts. You will need it later.

***

5. Open a bash terminal within VS Code to add the language config files.
```
TS_CONFIG=https://raw.githubusercontent.com/YizYah/testingWebinar/main/tsconfig.json
wget $TS_CONFIG -O tsconfig.json

INT_CONFIG=https://raw.githubusercontent.com/YizYah/testingWebinar/main/int-tests.config.cjs
wget $INT_CONFIG -O int-tests.config.cjs

GIT_IGNORE=https://raw.githubusercontent.com/YizYah/testingWebinar/main/.gitignore
wget $GIT_IGNORE -O .gitignore
:heavy_check_mark: This step will create the file exactly as it appears on the recipe.
```
:heavy_check_mark: The following files will show up: `tsconfig.json` `.gitignore` `int-tests.config.cjs`

# Notes 
* Prerequisite: [node](http://nodejs.org/en) should be installed
