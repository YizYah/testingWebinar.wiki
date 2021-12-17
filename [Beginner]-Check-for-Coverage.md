# Steps
1. Install [nyc](https://www.npmjs.com/package/nyc)
```
npm i -D nyc
```

***

2. Add coverage to npm scripts (on `package.json`)
```
"scripts": {
...,
"coverage": "nyc npm test",
}
```

***

3. Run at the command line
```
$ npm run coverage
```

# Notes
✔️ It's not necessary to get 100% coverage, but it's useful to know which lines are not getting coverage.