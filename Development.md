# Development

## Project layout

- `OpenStickStudio/` — macOS SwiftUI app: Models, Services, Views and assets.
- `OpenStickStudio.xcodeproj` — Xcode project for macOS 13+.
- `android/` — Android Kotlin/Compose app and shared pure-Kotlin domain module.
  - `app/` — UI, view models, JSch SSH/SFTP transport, Termux bridge.
  - `domain/` — commands, diagnostics, installer plan and Ducky Script parser.
- `README.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `CHANGELOG.md`.
- `openstick-installer/` — local upstream checkout, not part of this repository.

## macOS build

```bash
xcodebuild -project OpenStickStudio.xcodeproj \
           -scheme OpenStickStudio \
           -destination "platform=macOS" \
           -configuration Release \
           -derivedDataPath build build
```

The app is in `build/Build/Products/Release/OpenStickStudio.app`. It is ad-hoc
signed.

## Android build

```bash
cd android
ANDROID_HOME=~/Library/Android/sdk ./gradlew :domain:test :app:assembleRelease
```

Requirements: JDK 17, Android SDK 35. The release variant signs with the local
debug keystore for sideload builds; configure a private keystore before store
distribution.

## Architecture notes

- **macOS SSH:** `DeviceRuntimeService` runs `/usr/bin/ssh` with a temporary
  0700 `SSH_ASKPASS` helper, one combined probe per refresh. The console uses a
  PTY (`forkpty`) and answers the password prompt in memory.
- **Android SSH:** `JschTransport` owns one authenticated JSch session, with a
  mutex for exec, shell and SFTP channels. `DeviceSession` holds connection
  state and a reconnect path. File transfers probe the link, upload to a
  temporary remote name and download to cache before writing the picked
  destination.
- **Gadget edits:** both apps edit the existing configfs gadget, unbind before
  changes and restore the controller binding on failure. Never leave the stick
  without a bound UDC.
- **Diagnostics:** shell checks stay POSIX-sh only, print a short reason on
  failure and exit non-zero.
- **UI:** no nested tab bars on macOS; sidebar rows are top-level pages.

## Contributing

1. Open an issue with the app version, stick model, Debian/kernel version and
   the exact message shown. Do not include personal data.
2. Make a focused change and test it on real hardware when possible.
3. Update `CHANGELOG.md` and docs.
4. Open a pull request. By contributing you agree your work is released under
   the MIT License.

## Not published

`AGENTS.md`, `session*.md`, `sessions*.md`, build outputs, keystores,
`.DS_Store`, local installer checkouts and test folders are excluded from the
repository.
