<p align="center"><img src="images/cover.png" alt="Zeytin: surprise bags of fresh food at the end of the day in Izmir"></p>

<p align="center"><b>Eat for less in Izmir, save good food.</b></p>

<p align="center"><a href="https://apps.apple.com/tr/app/zeytin/id6844500250">Download on the App Store</a> · <a href="https://zeytin.app">zeytin.app</a> · <a href="https://israfet.me">israfet.me</a> · <a href="#how-it-works">How it works</a> · <a href="#how-it-is-built">How it is built</a></p>

A food rescue app for Izmir. Bakeries, cafes, restaurants and markets sell the fresh food left at the end of the day as low-price surprise bags. iOS 15 or later, in Turkish and English.

The source code is private; this page shows the app.

| Discover | Scan | Save | Izmir |
|---|---|---|---|
| ![Discover surprise bags](images/discover.jpg) | ![Pick up with a QR code](images/qr.jpg) | ![Pay a third of the price](images/price.jpg) | ![Food rescue in Izmir](images/izmir.jpg) |

## How it works

1. See today's bags nearby, in a list or on the map
2. Reserve one, then pay by card or at pickup
3. Visit the shop in the given time window, show the QR code and take the bag

Shops manage their bags and scan customer codes in the same app.

## How it is built

- **App:** Flutter and Dart, with OpenStreetMap-based maps, QR scanning, and light and dark themes
- **Backend:** Firebase Authentication, Cloud Firestore, Cloud Functions in TypeScript, Cloud Messaging and Crashlytics
- **Payments:** iyzico
- **Security:** Firestore security rules and App Check
- **Tests:** Flutter widget tests, plus tests for the Cloud Functions and the security rules

Made by [Baha Yenici](https://github.com/yenicibaha), co-founder and technical lead. All rights reserved.
