# Fresh Meat

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.3%2B-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/nfsprogramming/Fresh-Meat)](https://github.com/nfsprogramming/Fresh-Meat/releases/latest)

Halal meat delivery mobile application built with **Flutter** and **Firebase**, featuring Google Sign-In, live butcher pricing sync via **Telegram Bot & Google Sheets**, interactive delivery tracking, and cash-on-delivery checkout.

---

## Overview

Fresh Meat connects customers with local halal butchers for fresh mutton, chicken, and beef cuts. It includes a custom animated UI with a floating bottom navigation dock, weight-based ordering, live order tracking, an admin storefront editor gated by Firebase Firestore roles, and an optional serverless pricing backend in [`backend_automation/`](backend_automation/).

---

## Implemented Features

### Customer App
- **Branded Splash & First-Time Onboarding**: Animated Flutter splash screen (`SplashScreen`) paired with Android 12+ native splash branding (`#0B0306` background and circular logo) and a 3-slide onboarding flow gated by `SharedPreferences` (`fresh_meat_onboarding_seen`).
- **Google Sign-In Authentication**: Firebase Auth + `google_sign_in` login screen (`Continue with Google`) with local profile persistence.
- **Home Catalog & Cuts Menu**: Category switcher for **Mutton**, **Chicken**, and **Beef** (plus an inline **Fish** `COMING SOON` hero card directly on the home screen), hero carousel, category-specific cut filter chips, search bar, and animated kraft paper bag add-to-cart flight (`FlyToBag`).
- **Product Details & Weight Selection**: Individual cut pages with weight choices (`500 g`, `1 kg`, `2 kg`), pricing calculation, and add-to-bag animation.
- **Interactive Delivery Address Sheet**: Street map UI with drop-pin marker, GPS detection via `geolocator`, and saved address persistence.
- **Bag & Duplicate-Safe Checkout**: Delivery slot selection, payment method toggle (`Cash on delivery` / `UPI (GPay / PhonePe)`), and slide-to-order confirmation backed by UUIDv4 idempotency keys.
- **Order Tracking & Paper Invoice**: Embedded and standalone tracking screen with vector route map view (`RealMapView`), order status progression, and thermal receipt modal (`PaperInvoiceWidget`).
- **Butchers & Halal Assurance Tabs**: Browse partner butchers with cut filtering and view Halal accreditation/compliance details.

### Store Admin & Pricing Automation
- **Firebase Role-Gated Shop Admin**: `AdminShopScreen` checks the Firestore `admins` collection (`AdminRoleService`) before allowing edits to shop name, curated storefront photo, phone, address (with GPS fill), hours, FSSAI/Halal license numbers, and open/closed status.
- **Telegram Bot + Google Sheets Price Sync**: Optional Google Apps Script webhook (`backend_automation/telegram_sheets_bot.gs`) lets store owners update daily rates via Telegram commands (`/price mutton 850`) and log changes to Google Sheets. The app pulls live JSON rates via `PriceSyncService` with `SharedPreferences` caching.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Framework** | Flutter (Material 3) |
| **Language** | Dart (`>=3.3.0 <4.0.0`) |
| **State Management** | `provider` (`^6.1.2`) |
| **Fonts** | `google_fonts` (`^6.2.1` — `Unbounded` & `Manrope`) |
| **Firebase & Auth** | `firebase_core` (`^5.0.0`), `firebase_auth` (`^7.0.0`), `google_sign_in` (`^6.2.2`) |
| **Networking & Storage** | `http` (`^1.6.0`), `shared_preferences` (`^2.5.6`), `uuid` (`^4.4.2`) |
| **Device APIs** | `geolocator` (`^14.1.1`), `url_launcher` (`^6.3.3`) |
| **Android Build** | Kotlin Gradle Plugin `2.4.0` (resolved `2.4.10`), AGP `9.1.1`, Gradle `9.3.1`, Java 17, `targetSdk 35` |
| **Optional Backend** | Google Apps Script, Google Sheets, Telegram Bot API, Node.js webhook (`backend_automation/api_webhook.js`) |

---

## Project Structure

```text
Fresh-Meat/
├── .github/workflows/release.yml   # Tag-triggered Android APK build & GitHub Release workflow
├── android/                        # Android host project (adaptive icons, v31 splash styles, Gradle KTS)
├── assets/images/                  # App logo, avatars, splash hero, and meat cut imagery
├── backend_automation/             # Optional Telegram Bot + Google Sheets pricing backend
│   ├── api_webhook.js              # Serverless Node.js webhook handler
│   ├── README.md                   # Backend setup walkthrough
│   └── telegram_sheets_bot.gs      # Google Apps Script backend
├── delivery_address_preview.html   # Standalone UI prototype referenced by delivery_address_sheet.dart
├── lib/
│   ├── data.dart                   # Baseline catalog data, butchers, and cuts
│   ├── firebase_options.dart       # FlutterFire project configuration
│   ├── main.dart                   # Entry point (defers Firebase.initializeApp() past first frame)
│   ├── models.dart                 # Domain models (Product, CartItem, Order, ShopProfile, UserProfile)
│   ├── theme.dart                  # Color palette and typography helpers
│   ├── screens/
│   │   ├── admin_shop_screen.dart  # Firestore role-gated storefront admin editor
│   │   ├── bag_screen.dart         # Cart, slots, payment selector & slide-to-confirm
│   │   ├── home_screen.dart        # Cuts (incl. Fish Coming Soon card), Butchers, Orders & Halal tabs
│   │   ├── login_screen.dart       # Google Sign-In screen
│   │   ├── onboarding_screen.dart  # First-time 3-step onboarding walkthrough
│   │   ├── product_screen.dart     # Cut details & weight selection
│   │   ├── splash_screen.dart      # Animated Flutter splash screen
│   │   └── tracking_screen.dart    # Live order tracking & status timeline
│   ├── services/
│   │   ├── admin_role_service.dart # Firestore admins collection lookup + local cache
│   │   ├── auth_service.dart       # Firebase Auth + Google Sign-In wrapper
│   │   ├── location_service.dart   # GPS geolocation & reverse geocoding
│   │   └── price_sync_service.dart # Live Google Apps Script pricing sync & cache
│   ├── state/
│   │   └── app_state.dart          # ChangeNotifier state with SharedPreferences persistence
│   └── widgets/
│       ├── all_cuts_menu.dart      # Searchable category-filtered cuts list
│       ├── common.dart             # Reusable animated buttons, glass containers, painters & BagButton
│       ├── delivery_address_sheet.dart # Interactive delivery address picker sheet
│       ├── fly_to_bag.dart         # Animated kraft paper bag flight overlay
│       ├── google_user_avatar.dart # Google avatar / monogram widget
│       ├── liquid_motion.dart      # Spring-physics dock & category pill bar
│       ├── paper_invoice.dart      # Thermal receipt modal widget
│       ├── real_map_view.dart      # Vector tracking map view
│       └── steak.dart              # Product image renderer
├── test/                           # Unit and widget tests (21 tests across 8 test files)
├── LICENSE                         # MIT License
└── pubspec.yaml                    # Manifest, dependencies, and asset declarations
```

---

## Prerequisites

- **Flutter SDK** (stable channel; `targetSdk 35`, tested locally on Flutter 3.47+)
- **Dart SDK** `>=3.3.0 <4.0.0`
- **Java 17** and **Android SDK** (for Android builds)
- Optional: **Firebase project** with Authentication (Google provider) and Firestore (`admins` collection)

---

## Installation & Usage

```bash
git clone https://github.com/nfsprogramming/Fresh-Meat.git
cd Fresh-Meat
flutter pub get
flutter run
```

---

## Configuration

- **Firebase**: Android configuration lives in `android/app/google-services.json` and Dart options in `lib/firebase_options.dart`. Enable **Google Sign-In** in Firebase Authentication and create an `admins` collection in Firestore (document IDs matching admin emails with `role: "admin"` and `active: true`) to unlock `AdminShopScreen`.
- **Daily Price Sync**: In the app, tap your profile avatar → **Daily Pricing (Telegram & Sheets)** and paste your deployed Google Apps Script Web App URL. See [`backend_automation/README.md`](backend_automation/README.md) for setup steps.

---

## Testing & Verification

```bash
flutter analyze
flutter test
```

Latest local verification:
- `flutter test`: **21/21 passed**
- `flutter analyze`: **0 errors, 0 warnings** (26 `deprecated_member_use` infos for `package:flutter/material.dart` on Flutter 3.47+)

---

## Building & Downloads

Build a release APK locally:

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

Pre-built Android APKs are published under [**GitHub Releases**](https://github.com/nfsprogramming/Fresh-Meat/releases/latest).

---

## Limitations & Security Notes

- **Debug Signing Key**: `android/app/build.gradle.kts` currently signs `release` builds with the Android debug key. Configure a dedicated release keystore via `key.properties` before distributing on the Play Store.
- **API Key Restrictions**: `android/app/google-services.json`, `lib/firebase_options.dart`, and `lib/services/location_service.dart` contain client Google API keys in source control. Restrict them by Android package name (`com.fresh.meat`), SHA-1 fingerprint, and API scope in Google Cloud Console, and consider moving the Maps Geocoding key to `--dart-define`.
- **Android Build Warnings**: Flutter reports upcoming deprecation notices for Gradle `9.3.1`, AGP `9.1.1`, Kotlin `2.4.10`, and plugins applying KGP (`firebase_auth`, `firebase_core`).

---

## Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-change`).
3. Run `flutter analyze` and `flutter test`.
4. Commit your changes and open a Pull Request.

---

## License

Licensed under the [MIT License](LICENSE).
