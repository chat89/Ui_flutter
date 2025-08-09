# Weather App UI - Flutter (Figma-based)

This is a complete, runnable Flutter project implementing a weather UI inspired by the provided Figma file.

## What is included
- `pubspec.yaml` (dependencies)
- `lib/` folder with `main.dart`, models, providers, screens, widgets
- `assets/images/` placeholder and instructions
- Mock weather data (no external API)
- Instructions to run and notes about originality (no plagiarism)

## How to run
1. Ensure Flutter SDK is installed: https://flutter.dev/docs/get-started/install
2. Extract this zip.
3. Open the folder in Android Studio or VS Code.
4. Run `flutter pub get`.
5. Run `flutter run`.

## Project structure (where to add files)
- `pubspec.yaml` -> stays at project root. Add assets under `flutter: assets:` section.
- `lib/` -> place all Dart source files here. Entry point: `lib/main.dart`.
- `assets/images/` -> put exported Figma PNG/JPG files here. Then reference them from Dart using `Image.asset('assets/images/your.png')`.
- To upload to GitHub, push the project root (the folder that contains pubspec.yaml) to your repository.

## Notes about plagiarism
- All Dart code here is original and written for this assignment.
- Export your own images from Figma and add to `assets/images/` for final visuals.
