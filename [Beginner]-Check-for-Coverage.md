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

![step 2](https://lh4.googleusercontent.com/i16xx3hUiD4SxlZDOJA6SSOUQ3f-MRZdr15Oly42h3I2vKdAx9EKBdLy5tJI-6qkO-xfmAdUjcZfFq9N9dV-iPA6sPl9F8LANoWpXDAUYsSEXPL3uyzlFxfvcrGLopMiqpH2cJ8L)

***

3. Run at the command line
```
$ npm run coverage
```
![step 3](https://lh5.googleusercontent.com/bnn50wGpmy-DOLI38zuPFLYldxHWNT3I9_UIsQW61gAbhu4U0MbirQUbdWMFqKg4w39VewBS9vCvzuRLN7cP7S4tVOs0BMQuLvLXHSXRxWyjpsSONhGlkS252annpE_qSxeOA6bg)

# Notes
✔️ It's not necessary to get 100% coverage, but it's useful to know which lines are not getting coverage.