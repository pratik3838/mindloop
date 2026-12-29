# MindLoop — playable Android prototype

Four offline mini-games, local best score, daily streak and a 60-second challenge.

## Online APK (GitHub Actions)
1. Create a new repository on https://github.com/new.
2. Upload the contents of this folder, including `.github/workflows/android.yml` and `lib/main.dart`.
3. Open Actions → Build MindLoop APK → Run workflow (or push to main).
4. After the green check, download `MindLoop-debug-APK` from the run's Artifacts section.
5. Extract the ZIP and install `app-debug.apk` on Android. Allow installation from the selected source if prompted.

## Local build
Install Flutter and Android SDK, then:
```
flutter create --platforms=android --project-name mindloop --org com.mindloop --empty /tmp/mindloop_scaffold
cp -R /tmp/mindloop_scaffold/android ./android
flutter pub get
flutter run
flutter build apk --debug
```

The prototype has no ads, backend, account, or analytics. The APK is a debug test build, not for Play Store. Before release, verify brand name/package availability, add production signing, privacy disclosures, accessibility, localization, proper game testing, and Google Mobile Ads with test IDs before live IDs. Use an Android App Bundle (`flutter build appbundle`) for Play Store.
