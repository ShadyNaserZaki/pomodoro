# رَوّق · RAWWAQ (formerly EMBER)
An offline, interactive focus studio. Each world has a unique focus subject: light a candle, water a tree at its roots, feed a fish, or lift the sun onto the horizon. Drag the world-specific tool to its target or use the accessible start button. During focus, the candle melts, tree and fish grow, and the sun sets while the moon rises. Pausing freezes the real timer-driven progression. Extra care taps show a brief visual response without adding fake progress. The living objects remain at full growth during a break, then reset for a new focus. A finished focus opens an automatically running short or long break with a fresh candle. After a break you choose when to ignite again.

## Run
Flutter stable 3.50.4 + Dart 3.14.4 (tested), JDK 17+, Android Studio/SDK (for Android), Xcode/CocoaPods (for iOS).
```sh
flutter pub get
flutter analyze
flutter test
flutter run
flutter build apk --release
```
APK: `build/app/outputs/flutter-apk/app-release.apk`. For personal installation the existing debug signing configuration is used. To publish to a store configure your own release keystore, version and signing credentials. No credentials are bundled.
On iOS run `flutter build ios` on macOS after configuring signing. Desktop/web platform folders can be generated using `flutter create --platforms=web,windows,linux,macos .`; timer and layouts are portable but ambient and shake native integrations are supported on Android/iOS only.

## Behaviour
- A monotonic Stopwatch drives the active phase, not periodic-timer counts. UTC deadlines restore running state after restart; wall-clock recovery after full process termination necessarily depends on the device clock. Sessions are saved into a single versioned JSON preference, including running/paused phase, time remaining, cycle position, settings, history. Legacy EMBER history and settings are migrated once; previous versions did not persist in-flight timers.
- Pause freezes melt; shake (optional, two pronounced accelerometer peaks within 700 ms) extinguishes and pauses without discarding progress. Stop abandons an unfinished focus; finished sessions are retained. Only completed focus periods are logged. Every focus/break pair is independently named and timed; edit the round even during a phase, adjust remaining time without losing elapsed focus, finish early or skip, and choose automatic phase transitions.
- Remastered ambient audio has an in-app volume slider and optional wind feedback on shake. Ambient audio loops offline while the session is running and the app is foregrounded. Each world has an openly licensed non-musical recording. No microphone, accounts, network or analytics. Blow detection is explicitly unavailable. Haptics use platform feedback APIs.
- English + Egyptian Arabic RTL. System Arabic fallback shapes the text; Tajawal (Regular and Bold) is bundled for Egyptian Arabic and Inter for Latin text and timer numerals. Each world supplies its own full Material theme. All in-app illustrations are CustomPainter code. Native platform app icons are rendered from the same emblem. Only fonts and licensed ambient recordings are runtime assets.

## Source
`lib/state.dart`: time, persistence, statistics & settings. `lib/models.dart`: model types. `lib/screens/`: four screens. `lib/widgets/scene.dart`: code-painted worlds, candle and match. `lib/theme.dart` and `lib/strings.dart`: styling and localization.
`test/`: state-machine and layout tests.
See AUDIO_LICENSES.md for recordings' public-domain/CC0 provenance.
