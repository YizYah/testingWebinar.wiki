![create-project](https://lh3.googleusercontent.com/w5luy3JoNDbMp4s3fKzGMvgQnfRJ3816drdZ_iR0zAwsNR4kKkoHYX0vHTK28WJGX9ja3rvjEB2X6AwzpiQk6PlZg2uK09EuhN2kZYmLp_6Zir7Eqbo4xRrYL4nCHq3aav2pu-eZzaWC4QmrnfOGToFDAok2yVUjz9u3VHKrUBFP6C6RUAMJXVIrfrXgCxtAwW0oZ7dVTMAosbKBfODSpa2HTOJQBEdxEQ9UIK7aLMTgqOsYlFf51brex6RBmVEYSgkqK9ITtxiXcAGli76i2QzifmalIQJn2WRj9olqRZE-RVdNoVNlDKpe2He7y58v7Racfd48fGx8JWkqxvvOS4sOZrDKUYE7a5mduNrHLLqb45OAmZsJFRh8Q74JgzqsKzI_V_kFlgx4qQAJjR0HU3xZuxnoU_O59_DafAJt-ifgj2B3JqIuvH3QcPgpYEeWSEwGQUUcEhxjePbj0BqOPj_JSuskikb7VjaIPW1RR58i9M2qFeArfTzHTMhiUeZHBWm_uus0xjGhbOzGtyPkGryF0qpaXKrL9cRUq5i_3dwo0T_CpodcvSRsFG9uiGdn6Hm_iBv9HgQa0fTHZxmp4TCjM3I6nzzZFCXc-rHc_3Xf0TWwMeOS_kZwhkk94zFD6xoNKnuo1uR6V9LJyjywAN0NJeNaEWnX5jsBG7ZT5a-405zeCSu9twGwOfq8byhDJ8uc4OZ86_NsctBzrPo-p6s=w569-h224-no?authuser=0)

# Steps
1. Initiate project in directory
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


2. Add test runner config ([AVA](https://www.npmjs.com/package/ava) settings in `package.json`)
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

:heavy_check_mark: Go to **extensions** on VS Code and look for `ava-recipes` then install it. This will allow you to easily add snippets by typing the keywords. It automatically fills in the information you need.

***

3. Add language config (`tsconfig.json`)
```
{
 "compilerOptions": {
   "declaration": true,
   "importHelpers": true,
   "module": "commonjs",
   "outDir": "lib",
   "rootDirs": ["./src", "./test"],
   "strict": true,
   "target": "es2017"
 },
 "include": [
   "src/**/*"
 ]
}
```
:heavy_check_mark: This step will create the file exactly as it appears on the recipe.

# Notes 
* Prerequisite: [node](http://nodejs.org/en) should be installed
