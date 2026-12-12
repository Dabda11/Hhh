# Hand Hygiene Audit

App for the infection control team's hand hygiene audits (WHO 5 moments, 25 observations per form),
with ward-wise and ICU-wise compliance sheets, a monthly report and Excel exports.

- **Android:** download the APK from the latest release:
  https://github.com/Dabda11/Hhh/releases/latest/download/HH-Audit.apk
- **iPhone / any browser:** https://dabda11.github.io/Hhh/ (Safari → Share → Add to Home Screen)

## How it is built
- `www/` — the app (plain HTML/JS). Data and sign-in use Firebase (Firestore + Email/Password auth).
- `www/firebase-config.js` — the Firebase web config for this project.
- `firestore.rules` — paste into Firebase console → Firestore → Rules.
- `.github/workflows/build.yml` — on every push to `main`, deploys `www/` to GitHub Pages and builds
  the Android APK with Capacitor, published as a release.
- `signing/` — the APK signing key, encrypted with the `APK_KEY_PASS` repository secret. The first
  build with that secret creates the key; without the secret the APK uses a temporary debug key.

## Adding users
Firebase console → Authentication → Users → Add user (email + password).
