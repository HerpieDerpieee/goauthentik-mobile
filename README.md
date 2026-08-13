
# Authentik Mobile Client (Flutter)

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)](https://flutter.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A dedicated, native mobile client built with **Flutter** for [Authentik SSO](https://goauthentik.io/). 

Authentik uses a dynamic state-machine flow architecture rather than static forms. This app acts as a **component-driven engine** that renders stages dynamically, supporting custom user/admin authentication flows, multi-factor authentication (TOTP/Passkeys), and session management natively on iOS and Android.

---

## Features

- **Dynamic Flow Engine:** Renders Authentik flow stages dynamically (`ak-stage-identification`, `ak-stage-password`, `ak-stage-authenticator-validate`, etc.).
- **Multi-Flow Selection:** Query and switch between available authentication flows (e.g., standard login vs. elevated admin flows).
- **Flexible MFA:** Seamless TOTP PIN entry, Duo pushes, and WebAuthn/Passkey handling.
- **Native OS Security:** 
  - Token and session persistence in iOS Keychain / Android EncryptedSharedPreferences via `flutter_secure_storage`.
  - Native biometric app locking (FaceID / TouchID / Fingerprint) on resume.
  - `FLAG_SECURE` on Android & window blur on iOS to prevent screenshot leaks in task switchers.
  - Self-hosted custom CA & certificate pinning support for homelab environments.
- **Platform Native Experience:** Material 3 Dynamic Color (Android) & Cupertino design guidelines (iOS) with native AutoFill support.

---

## Architecture Overview

Authentik flows are executed sequentially through the backend executor endpoint:

The app handles state transitions, cookie jar persistence (`sessionid` and `authentik_csrf`), and renders the matching native UI component for whichever challenge Authentik issues next.

---

## Getting Started

### Prerequisites

* [Flutter SDK](https://docs.flutter.dev/get-started/install) (3.x or higher)
* Android Studio / Xcode for platform deployment
* An accessible Authentik instance

### Local Setup
todo


---

## Project Structure
todo

---

## License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.

---
