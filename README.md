# SACHI KEYBOARD PRO — Full Starter Project (v2.0)

## What is included
- Android IME (can be enabled as the device keyboard)
- English, Sinhala Unicode and Tamil Unicode layouts
- Offline English-romanized-Sinhala phrase conversion and Sinhala-to-English word lookup
- Word suggestions for the bundled Sinhala lexicon
- Manual convert button (⇄) and conversion on Space for English mode
- Emoji, symbols, shift, backspace, enter and language switching
- Settings screen: themes, vibration, sound, auto-capitalization preference and phonetic toggle
- No Internet permission; typed text is not uploaded or logged by this app

## Important translation limitation
This is **offline transliteration / phrase lookup**, not a general-purpose semantic translation engine. The included dictionary handles common words and phrases (for example `mama` → `මම`, `oyata` → `ඔයාට`, `kohomada` → `කොහොමද`). Unknown words remain unchanged. The reverse direction uses a small Sinhala-to-Roman lookup. Extend `OfflineSinhala.kt` with more words to improve coverage. Full natural-language translation for arbitrary sentences requires a much larger on-device language model or a translation service; this project intentionally does not use the internet.

## Build APK
1. Use Android Studio on a computer (Android Studio is not normally available as a full build environment on Android phones).
2. Open this project folder.
3. Let Gradle sync. Install Android SDK Platform 35 if Android Studio asks.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio displays the APK output path, usually `app/build/outputs/apk/debug/app-debug.apk`.

## Enable keyboard
1. Install the APK on your Android phone.
2. Open the SACHI KEYBOARD PRO app.
3. Tap **Enable SACHI Keyboard** and enable it in Android settings.
4. Tap **Choose SACHI Keyboard** and select SACHI.

## Privacy
- The app requests no network permission.
- It does not collect clipboard contents automatically.
- Avoid using third-party keyboards for passwords or sensitive text unless you trust their implementation.
