# Installation

## Release downloads

Version 1.0.0 is on the
[Releases](https://github.com/Einnovoeg/OpenStickStudio/releases) page.

| Platform | Asset |
| --- | --- |
| macOS 13+ | `OpenStickStudio-1.0.0-macOS.zip` |
| Android 8.0+ | `OpenStickStudio-1.0.0-Android.apk` |

### macOS

1. Unzip the archive and move `OpenStickStudio.app` to Applications.
2. First launch: right-click the app and choose **Open**, or approve it in
   **System Settings → Privacy & Security**. The build is ad-hoc signed and not
   notarized.
3. If needed, clear the download quarantine flag:

   ```bash
   xattr -dr com.apple.quarantine /Applications/OpenStickStudio.app
   ```

### Android

1. Copy the APK to the phone and open it.
2. Allow installation from unknown sources for the file manager or browser.
3. The APK is a sideload build. It is not on Google Play.

## Requirements

- macOS build: macOS 13+, Xcode 15+.
- Android build: JDK 17 and Android SDK 35. The Gradle wrapper is included.
- Android run: Android 8.0 (API 26) or newer.
- Flashing from macOS: Python 3.9+ and the upstream installer checkout.

## Upstream installer setup (macOS)

The macOS app drives the upstream installer; it does not contain a copy.

```bash
git clone https://github.com/Basistiy/openstick-installer.git ~/openstick-installer
cd ~/openstick-installer
python3 -m pip install -r requirements.txt
```

In the app, open **Tools → Installer checkout → Choose installer folder…** and
select the folder that contains `main.py`.

The app also searches `~/openstick-installer`,
`~/Downloads/openstick-installer`, `~/Projects/openstick-installer`, the
`OPENSTICK_INSTALLER` environment variable, and `openstick-installer/` in the
app's Resources.

## Build from source

macOS:

```bash
git clone https://github.com/Einnovoeg/OpenStickStudio.git
cd OpenStickStudio
xcodebuild -project OpenStickStudio.xcodeproj \
           -scheme OpenStickStudio \
           -destination "platform=macOS" \
           -configuration Release \
           -derivedDataPath build build
```

Android:

```bash
cd android
ANDROID_HOME=~/Library/Android/sdk ./gradlew :app:assembleRelease
```

The APK is in `app/build/outputs/apk/release/app-release.apk`.
