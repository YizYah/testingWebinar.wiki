![check-coverage](https://lh4.googleusercontent.com/NDWTWJtMcGF9YJDXRJsmN2KbM_pu7GsQNyIWjDhbxnVKfll98Jr_GezUtaxtaoPZ0CZr8QG_PJBxfNIt1Zk0hsODnsZfKinUz-Lz1dzeTicYK4Lo4tY005DG0nCCt8iJ9WFKpgim=s0)

# Steps
1. Install [nyc](https://www.npmjs.com/package/nyc)
```
npm i -D nyc
```

***

2. Add `coverage` to scripts
```
"scripts": {
...,
"coverage": "nyc npm run test"
}
```

***

3. Run as needed
```
$ npm run coverage
```

# Notes
