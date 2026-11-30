# Palay Weight Tracker

A Flutter Android application for recording palay sack weights, applying deductions, calculating payment, saving records in SQLite, and exporting data to PDF and DOCX.

## Features

- Add/edit records with owner name, date, price per kilogram, and deduction percentage.
- Calculator-style numeric keypad for safe mobile weight entry.
- 10x10 sheet grid with automatic column-first fill pattern.
- Automatic column totals, sheet totals, and overall weight summaries.
- Deduction and final payment calculations matching the handwritten workflow.
- SQLite persistence for offline use.
- PDF and DOCX export with printable tables and summary pages.
- Search, open, edit, and delete records.

## Prerequisites

- Flutter SDK installed and available in PATH.
- Android Studio with Android SDK or a connected Android emulator/device.

## Run locally

1. Open a terminal in this folder.
2. Run:
   ```bash
   flutter pub get
   flutter run
   ```
3. Use an Android emulator or a connected Android device.

## Build APK

```bash
flutter clean
flutter pub get
flutter build apk --release
```

The APK will be generated in:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## Notes

This repository was scaffolded for a Flutter Android app in the workspace. The environment used here did not include a Flutter SDK in PATH, so the project could not be compiled in this session. The source files are in place and ready to run on a machine with Flutter installed.
"# PalayGo" 
