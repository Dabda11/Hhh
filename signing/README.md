The Android signing key is created by the first build that runs with the `APK_KEY_PASS`
repository secret set, encrypted with that secret, and committed here as `hhaudit.jks.enc`.
Keep the secret's value safe: every later APK must be signed with the same key so that
phones can update the app without uninstalling it.
