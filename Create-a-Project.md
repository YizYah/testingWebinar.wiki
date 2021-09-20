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

# Notes 
* Prerequisite: [node](http://nodejs.org/en) should be installed
