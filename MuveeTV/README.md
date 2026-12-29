# Muvee TV

A minimal Android TV WebView wrapper for https://new.muvee.top/.

## Target
- ARMv7 (`armeabi-v7a`)
- Android API 23+
- TV launcher entry point
- Full-screen WebView, JavaScript, DOM storage, cookies, remote navigation and HTML5 video fullscreen callbacks

## Build APK
The included GitHub Actions workflow builds a debug-signed APK. Create a GitHub repository, upload these project files, then open **Actions → Build Muvee TV APK → Run workflow**. Download the `MuveeTV-ARMv7-debug` artifact; inside it is `app-debug.apk`.

For a local build with JDK 17 and Gradle 8.9:

```bash
gradle assembleDebug
```

Output: `app/build/outputs/apk/debug/app-debug.apk`.

## Important compatibility note
This is a first-pass WebView wrapper, not a verified Muvee playback client. Actual playback depends on the TV's Android System WebView/Chromium version, supported codecs, MSE implementation, and any site-side anti-embedding or DRM restrictions. Test browsing, login, audio selection and a full movie before treating it as finished.
