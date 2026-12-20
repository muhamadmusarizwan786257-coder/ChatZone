# ChatZone

ChatZone is the supplied chat demo packaged as an Android app. The public repository builds an installable APK automatically on pushes to `main` and on version tags.

## Download

Open the repository's **Releases** page and download `ChatZone.apk` from the latest release. You can also download the APK from the **ChatZone-APK** artifact on a successful Actions run.

## Build locally

Install JDK 17, Android SDK Platform 35, and Gradle 8.9, then run:

```sh
gradle assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`. GitHub Actions also names a copy `ChatZone.apk` and attaches it to the release.

## Demo limitations

This version stores accounts and messages locally in the app's browser storage. It does not sync chats between phones, and the Call/Video buttons are placeholders. Do not use a real password; this demo stores passwords locally without production-grade authentication. Microphone and media access are requested only when used.
