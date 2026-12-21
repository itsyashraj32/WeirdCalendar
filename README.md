# Weird Calendar

A Kotlin and Jetpack Compose calendar with a home-screen icon designed to show the day of the month.

## Install on Android

[Download the signed APK · v1.0](https://github.com/itsyashraj32/WeirdCalendar/releases/download/v1.0/WeirdCalendar-1.0.apk)

Use Android 8.0 or newer. Open the downloaded APK on your phone and follow Android’s installation prompts. The original signed build declares Android 7 support but uses date APIs introduced in Android 8. Its launcher icon can stay on day 01.

SHA-256 for the APK

`6c94c6b43d19a70d86693e57d1459a4ff011be14e346c242ba60672ef0bc1cae`

## Build from source

[Download the updated source · v1.0.1](WeirdCalendar-source.zip)

The source includes all 31 launcher aliases, enables the next icon before disabling the old one, and responds to date and time changes. The minimum SDK is now 26. These changes are newer than the signed APK.

1. Extract the ZIP and open the folder containing `settings.gradle.kts` in Android Studio.
2. Install Android SDK 36.1 and let Gradle sync.
3. Run the app on an Android 8+ device or build from the project folder.

```sh
chmod +x gradlew
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

The debug build and unit test task passed. Icon refresh timing depends on the launcher and still needs device testing. Signing keys are excluded.

## License

Yashraj Singh’s original code is available under the [MIT License](LICENSE). You may use, modify, redistribute, and sell it. Keep the copyright and license notice with copies or substantial portions of the code. Third-party components retain their own licenses.
