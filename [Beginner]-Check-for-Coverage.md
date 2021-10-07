[<img src="https://lh6.googleusercontent.com/9gF_ephFUyxShJiQVzr5ReEZZzGMxpFLls32wevhsWB1iJfKR0JmH0QqkiBFRUA4FJTmBqt6jgOzoz-yDjjOfnYNzlu0K1MKLsP1N0jN3fmHyanE7hfHKEt_GpOsmwOUnAcMpAO0=s0" width="450"/>](check-coverage)

# Steps
1. Install [nyc](https://www.npmjs.com/package/nyc)
```
npm i -D nyc
```

***

2. Add coverage to npm scripts
```
"scripts": {
...,
"coverage": "nyc npm run test"
}
```

***

3. Run at command line
```
$ npm run coverage
```

# Notes
