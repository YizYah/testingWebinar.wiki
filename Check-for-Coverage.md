![check-coverage](https://lh3.googleusercontent.com/agLYMMyxMCoMzei1X1WnQ6IbxQ9zJ6_gG83u5I0KoXqx9C5FahO5RxMSB3-J_eS2X4dSf0UmjBXp4257KrClHWAqnrhouIXsA49tpTirhnMYe5ABIV0t-c6S033APDNdVCATJ_J7nrZ5-JFeTGAL_VqZFghLIj64of9m9-OZdEsiHpQN1tThSAtraf6iGmWGUI1Fb8X_XcAUvhaIwZv5NSuy0qswPeECEapg7dtGl2d2GKBBNFsLuh5pkbosfv95gELq7rjZKUu78KUGA7Q1SJEHU_RBM7W-jwRN8pP5uerS3pqxFmQ4FUbLbPfa6rhq3yRdcUS6xtEi1o5zSsNUAs_Sia2lHwywkSCUe9FLh03lOsKYMs1jCW7THUL2WHvuUXkzQq8jTcwmWJW4TQCn4QlkpHKtpD8No5qQBWNPYM-7N9RV8W2ex9v23pBOn8uPZcC63W-ztoTO8LxasEw_X_3upGhbz0MScZ8J-osOPEHX8V0o_RZqZsRt1yxM1A22BOIEcDb_wXmKQGdpLdtImnw0tnNHSRafcLSRoRfQr2hNA7llJu2RrrODG7ow2cRZOZQVK_eXfev9oYlxi1sdjt5ETgzTm2KIx1HKPelSiK1hh1MsRSO22vZSvspl1jZW-k_WgphjTR3cj5DcWemtpjvewT_OVPjYj10-_SANKxaN4x-6V6AY7OpfeTAo27nyILIo8sMzz2F2qsaacbnwEY0=w569-h224-no?authuser=0)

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
