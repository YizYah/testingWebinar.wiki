# Steps
1. Initiate project in directory
2. Add test runner config (AVA settings in package.json)
3. Add language config (tsconfig.json)

# Sample
Step 1:
```
mkdir $NAME
cd $NAME
npm init -y
npm init ava
npm i -D  typescript ts-node
mkdir src
mkdir test
```

Step 2:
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

Step 3:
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
