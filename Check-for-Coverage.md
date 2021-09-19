# Steps
1. Install nyc
```
npm i -D nyc
```
2. Add `coverage` to scripts
```
"scripts": {
...,
"coverage": "nyc npm run test"
}
```
3. Run as needed
```
$ npm run coverage
```

# Notes
