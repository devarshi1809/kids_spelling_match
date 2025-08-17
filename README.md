# Kids Spelling Match (Flutter)

A simple, attractive game for children to match an image with its correct spelling. 
- 5 sample items: cat, apple, ball, car, dog
- Tap letters to build the word. Wrong letters shake; correct word triggers confetti and a fun sound.
- "Hear word" button uses on-device Text-to-Speech (no internet needed).
- Clean, kid-friendly UI with big buttons and rounded cards.

## Run

1. Ensure Flutter SDK is installed and Android Studio has Flutter/Dart plugins.
2. Open this folder in Android Studio (or VS Code).
3. In terminal, run:
```bash
flutter pub get
flutter run
```
(Or press the green Run button in Android Studio.)

## Customize

- Add new images in `assets/images/` and include the correct filename (e.g., `train.png`).
- Add the item in `lib/data.dart`. The `answer` should match the filename word.
- Update `pubspec.yaml` assets if you add new files.