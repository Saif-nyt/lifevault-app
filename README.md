# LifeVault Android

Native Android app (Kotlin + Jetpack Compose) connecting to existing LifeVault backend.

## Setup
1. Open project in Android Studio.
2. Sync Gradle.
3. Ensure backend running at http://localhost:5000.
4. Run on emulator (10.0.2.2 maps to host).
5. For device, update API_BASE_URL.

## Implemented (MVP)
- Auth (login/signup)
- Dashboard
- Archives list/create/delete

## Notes
Backend supports Bearer token via Authorization header (protect middleware). Android stores token via secure storage (to be wired).# lifevault-app
