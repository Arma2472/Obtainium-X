# UIxdev Obtainium X

UIxdev Obtainium X is an independently installable UIxdev build of Obtainium, an Android app manager that installs and updates apps directly from their upstream release sources.

## Android identity

- Display name: **Obtainium X**
- Android application ID: `com.uixdev.obtainiumx`
- Android Gradle namespace: `dev.imranr.obtainium` (kept unchanged for compatibility with the existing Kotlin and Flutter platform-channel code)
- Build flavour: `normal`
- Upstream project: [ImranR98/Obtainium](https://github.com/ImranR98/Obtainium)
- Upstream fork: [Arma2472/Obtainium-X](https://github.com/Arma2472/Obtainium-X)

The new application ID lets this build coexist with the upstream Obtainium installation. It does not inherit the upstream app's signing certificate; Android updates require subsequent builds to use the same UIxdev signing key.

## Build

Requirements: Flutter SDK compatible with the constraints in `pubspec.yaml`, Android SDK, and Java 21.

```bash
git submodule update --init --recursive
flutter pub get
flutter analyze
flutter build apk --flavor normal --debug
```

The debug APK is signed with the standard Android debug key and is intended for testing. For distribution, configure a private release keystore in `android/key.properties` and keep that keystore secure. Never commit signing passwords or private keys.

A GitHub Actions workflow named **UIxdev Android build** can build a test APK manually from the Actions tab.

## Licensing and attribution

This project is based on Obtainium and is distributed under the **GNU General Public License v3.0**. Keep the GPL-3.0 license and applicable copyright notices, make the corresponding source available when distributing binaries, and document your modifications. Obtainium and its original branding remain the upstream project's trademarks/identity; this fork uses the UIxdev name for its own build.

See [LICENSE.txt](LICENSE.txt) and the upstream [Obtainium repository](https://github.com/ImranR98/Obtainium).
