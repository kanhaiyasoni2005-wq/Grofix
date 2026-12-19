# Grofix

Grofix is an Android app for browsing groceries and local services in Bhind, Madhya Pradesh. This repository contains the customer-facing Flutter app.

[View Grofix on Google Play](https://play.google.com/store/apps/details?id=com.aethon.grofix) · [Companion admin app](https://github.com/kanhaiyasoni2005-wq/grofix_admin)

## What the app covers

- Browse categories and products, add items to a cart, and review an order before checkout.
- Sign in with Firebase Authentication. The app uses Cloud Firestore for data and Provider for app and cart state.
- View order details and tracking. The checkout flow integrates the Cashfree payment SDK.

## Run locally

Install Flutter with Dart `^3.10.7` support and set up an Android emulator or device.

```sh
git clone https://github.com/kanhaiyasoni2005-wq/Grofix.git
cd Grofix
flutter pub get
flutter run
```

Use a Firebase development project and authorized test accounts for Auth and Firestore. Product and order screens need test data. Configure payment and location services for your development environment before testing those flows. Use Cashfree sandbox credentials on the server; never place merchant secrets in the Flutter app.

| Path | What it contains |
| --- | --- |
| `lib/main.dart` | Firebase initialization and app state setup |
| `lib/repository/screens/` | Product browsing, cart and checkout screens |
| `lib/provider/cartProvider.dart` | Cart state |
| `lib/orders/` | Order views |
| `lib/services/` | App service integrations |

Start with `flutter analyze`. On a test device, check sign-in, add a product to the cart, and confirm that order review shows the selected items and quantities.
