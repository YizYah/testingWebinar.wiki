![check-coverage](https://lh3.googleusercontent.com/6Aol1YSrBbD0e4LJxa8lHvKS-GMslIhlrbr4O18LEuZ5dBv0h4VykFrXxq9dpC8pDEkMQeGEZC89xUJzzWRgEQsCDkI_r3HaydXeilBOTRPsovSJ1lvFyWa8qLmO2ry0kTE-8gSyc5yXdql8uKpNlkXXpKxlwPaw0XASolLNpx1Bzk1sEZOnbUiHW9Tc7hHAtlOesgu5jN5A5FzTuj30mLvRZxTpr5BleVtQIWil-bT08hZzFE1If-d7iXDFdXWl8reAmI8AiCKv_FETeXhhJSwFq2XSzCmQSytzPtKwMMqn2brnLbmJwDigQilV_7wUu1FU0ybCMmgH3iw-EhAEPelZi1ADh4iRPKQ8Lxya_RCdg9dxFyM2EqgBiILEE_fzXkmuNf0cXyQaHo2c8DpP8fybtKCzrcNDrMPVJfgoM7fDolFHdrbPgQ437gWftPLKL8WvMbPPWBYxC3vEGjz2D3Uju2rNfY5eqpLNGcBG4_vTIGwOCtYzz-ihChBb52J_jvbXnaJ-M46iqwghSY5rSsEUlxzmKg0jNgoZ0-8uSwhlGp4E2P6uPZE1oSLwQ6fOgzACbcAZRrLzRI5ExRiSW8ZyE8zGCm8TKb9uRP7bqE9AFn4R7Q8o4uZRNzcaHdKdXVsdWFXzeoOXC6oFSHTfo-uekUJ9KhWOFFiytVEJbENFDPn6V8XGT53tqN7FKvVkmm0UzMw8M2vnAha833_Zdbw=w569-h224-no?authuser=0)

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
