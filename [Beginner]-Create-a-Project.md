[<img src="https://lh5.googleusercontent.com/32C4mztlfD0BNxALV9U2p2lR3bE1zsO0ECb8G63amFM53KgNeH08LpYgKOyUKn9KYta6Abdgi72F6Nbe4D1UIiH7fJ8lv4g7GZjOT0AwmjQRs6ZL8DyCJzYF_VaKStsrFa3H1YYg=s0" width="450"/>](create-project)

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
