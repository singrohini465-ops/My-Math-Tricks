# My Maths Tricks — Version 2.0 Offline Bilingual Android Starter

## Product decisions implemented
- Bengali + Hindi language switch
- Text-based notes: concept, formula and worked example
- No login or account required
- Offline-first operation
- SSC GD, SSC CGL, Railway, RPF and Police exam selector
- Chapter list and topic detail pages
- 10-question sample MCQ practice with explanations
- Quiz attempts, best score and wrong-question list saved locally on the device using SharedPreferences

## Build an APK
1. Install Flutter SDK and Android Studio (with Android SDK).
2. Extract this ZIP.
3. Open the extracted project folder in Android Studio or VS Code.
4. Run `flutter pub get`.
5. Connect an Android phone with USB debugging enabled, or start an emulator.
6. Run `flutter run` to test.
7. For a release APK run: `flutter build apk --release`.
8. APK output: `build/app/outputs/flutter-apk/app-release.apk`.

## Important content note
The included ten MCQs and ten topic summaries are starter/sample educational content. They are not represented as verified previous-year questions. Before public release, expand each chapter with reviewed notes, question explanations, difficulty tags, exam tags, and independently checked PYQs.

## Local data
Quiz attempt count, best score, language choice and wrong question IDs are stored locally on the device. Clearing app data or uninstalling the app may erase this data. No cloud sync is included.
