# AmicaPura — Future Edition (Ready for Codemagic)
- Flutter app with **animated neon background** (fast & energetic) and **glassmorphism** cards.
- IT/EN localization stubs.
- Stripe Connect (15% commission) — implement backend endpoint to create PaymentIntent with `application_fee_amount = 15%` and `transfer_data.destination` set to provider account.

## Build locally
```
cd flutter_app
flutter pub get
flutter run
```

## Build for iOS/Android with Codemagic
- Connect the repo or upload this zip.
- Ensure you add iOS signing (Apple account) and Android keystore.
