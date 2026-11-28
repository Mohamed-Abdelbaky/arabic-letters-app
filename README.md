# Arabic Letters Tracing App (حروفي العربية)

A complete offline Flutter application designed for children to learn how to write Arabic letters through interactive touch tracing, cheerful rewards, audio pronunciations, and persistent progress tracking.

---

## 🌟 Key Features

1. **Complete Arabic Alphabet (28 Letters)**:
   - Ordered from **ا** to **ي**.
   - Clear visual progression showing completed, current, and locked levels.

2. **Multi-Stroke Letter Tracing**:
   - Step-by-step stroke guidance with numbered start points and direction arrows.
   - Real-time touch tracking that validates proximity to the letter path.
   - Gentle guidance back to the path when moving away (no penalties or stressful timers).
   - Confetti celebration and cheerful sound effects upon completion.

3. **Learning & Rewards**:
   - Each completed letter reveals its name and a colorful example word with illustrations (**ا — أسد**, **ب — بطة**, etc.).
   - Earn stars and stickers for completed levels.
   - Text-to-speech audio pronunciation (fully offline compatible).
   - Optional sound effects with a prominent mute toggle.

4. **Progress & Persistence**:
   - Automatically saves completed letters and stars locally using `SharedPreferences`.
   - "Resume" button on the home screen to instantly continue from the last letter reached.
   - Zero login required, 100% offline functionality, and child-safe environment (Right-to-Left Arabic layout).

---

## 📁 Project Structure

```text
arabic_letters_app/
├── lib/
│   ├── main.dart                  # App entry point & routing
│   ├── models/
│   │   └── letter_data.dart       # Arabic letters dataset & stroke definitions
│   ├── screens/
│   │   ├── letter_selection_screen.dart # Level grid & progress header
│   │   ├── tracing_screen.dart    # Interactive canvas tracing & validation
│   │   └── reward_screen.dart     # Celebration & example words
│   ├── services/
│   │   ├── audio_service.dart     # Text-to-speech & sound player
│   │   └── progress_service.dart  # Local storage & progress persistence
│   └── utils/
│       └── app_theme.dart         # Child-friendly theme & colors
├── android/                       # Android app configuration & manifest
├── assets/
│   ├── images/                    # Example illustrations
│   └── audio/                     # Sound effect assets
└── pubspec.yaml                   # Dependencies & asset configuration
```

---

## 🚀 How to Build and Run

Since Flutter and Android SDK are not pre-installed in this specific environment, follow these simple steps to run the app and generate the APK on your machine:

### 1. Prerequisites
- Install **Flutter SDK** (https://docs.flutter.dev/get-started/install)
- Install **Android Studio** & Android SDK / Command-line Tools.

### 2. Open Project & Get Dependencies
Open your terminal in the project folder and run:
```bash
cd arabic_letters_app
flutter pub get
```

### 3. Run on Device / Emulator
Connect an Android device with USB Debugging enabled, or start an Android Emulator, then run:
```bash
flutter run
```

### 4. Build Release APK & AAB
To generate a production-ready installable APK and Android App Bundle (AAB):
```bash
# Build APK
flutter build apk --release

# Build App Bundle (for Play Store)
flutter build appbundle --release
```
- **APK Location**: `build/app/outputs/flutter-apk/app-release.apk`
- **AAB Location**: `build/app/outputs/bundle/release/app-release.aab`
