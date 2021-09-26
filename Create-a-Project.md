![create-project](https://lh3.googleusercontent.com/btSDbSHQOLPIj4p-cxRyZiatTPPFUFr6zAUdX5sSWxCFDGLeRVIr8y7NvSbRbA6PBHLNL4n9Z8ODDs0FVQrfBuua_hl2gRO0NOciEvHUynmu3ToZSy7ALr2fyKNKwafFLfCG5Zt5NkXYFzKZ-szF7ymKK-Dd-9_GHlzBrR_T1Bvbk6lZ8BE0N96VbXdiA2XTEW2k70780cCwmCCDSuydE71SLDoIstYp0I_wawMJBf3VDolCHX77aUUKLisBwlST7ZCa2TKqoxYfMnV6lUbU963VkXUHEm19Wuoov3QFetNBSHplXhFO1kuIIff2ZLeo54q-BvEDJY4FKPcL0HyqgCFJkcXGHdonr7T1boeRGacrRnZNPbhfizJ9JnVaDFDsTh4fmojC492tgK_FQmIjopYhssS-kjHiD4Gk_V2k0CjXlfmzju3XIM_DLLnn6yXDn8zoMqlXnKBs1ZKHzpHeEuP_zYAO9VxELK6vHFRWAagXIF2EgFKPBkfEihZ9Ur7XAqKse24ACCSyhOKTmbiLokg80htfLYGi5yRmyn2FT9GjsAxbm_WLSbQVpGyN9LVhnwnh5Ej6hl0gehP8dUaAZbEV4s40M0fFqekg4i0UNNSDWo43hnQKoNGWV9vtBHLFa8dlbclxpTkPM5yEDJGdkK8N6gXuDtke_OW7Iu9Rq-_kz6nHM6NFB-Rv2JZc4NLaylrp8DX8XkQM4o2ZQVdHS8w=w569-h224-no?authuser=0)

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
