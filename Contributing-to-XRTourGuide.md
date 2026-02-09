# Authoring platform

# Mobile application

## Getting Started
1.  Fork the repository.
2.  Clone your fork locally.
3.  Create a new branch for your feature or fix (`git checkout -b feature/new-feature`).

## Code Guidelines
*   Follow standard Dart/Flutter style conventions [here](https://dart.dev/effective-dart/style#formatting).
*   If you modify native code (Android/iOS), make sure to test on physical devices due to heavy camera usage.

---

## New Translation Guide

XR Tour Guide natively supports multiple languages. The base language is currently Italian (`it-IT`).

### File Structure
Translations are located in:
`mobile/assets/translations/`.

Each JSON file represents a language (e.g., `it-IT.json`, `en-US.json`).

### How to add a new language

1.  **Create the file:**
    Create a new JSON file in the `assets/translations/` folder with the correct locale code (e.g., `es-ES.json` for Spanish).

2.  **Copy the structure:**
    Copy the content of `it-IT.json` into your new file. This file acts as the "source of truth" for all available keys.

3.  **Translate the values:**
    Modify the values (the right side of the colon) by translating them into the new language. **Do NOT** change the keys (the left side).

    *Example:*
    *Original (it-IT.json):*
    ```json
    "navigate_to_waypoint": "Naviga verso questo Waypoint"
    ```
    *New (en-US.json):*
    ```json
    "navigate_to_waypoint": "Navigate to this Waypoint"
    ```

4.  **Variables:**
    Pay attention to strings containing variables in curly braces (e.g., `{count}`, `{date}`). These **must not** be translated, but they can be moved within the sentence if grammar requires it.

    *Example:*
    ```json
    "category_results": "{category}: {count} Risultati"
    // In English:
    "category_results": "{category}: {count} Results"
    ```
    
5. Language Registration
After creating the JSON file, you need to register the new language in the EasyLocalization initialization in `main.dart` by adding `'es', 'ES'` to the `supportedLocales` list.

    *Example in main.dart:*
    ```dart
    runApp(
        EasyLocalization(
          supportedLocales: const [
            Locale('en', 'US'),
            Locale('it', 'IT'),
            Locale('es', 'ES'),  // <-- Add Here
          ],
          path: 'assets/translations', // Path to your translation files
          fallbackLocale: const Locale('en', 'US'),
          child: const ProviderScope(child: MyApp()),
        ),
      );

    ```

### How to add a new string

If you're developing a new feature that needs text:

1.  Add the new key and value in `it-IT.json`.
2.  Add the same key in **all** other existing language files.
3.  Use the key in Flutter code via the localization method (e.g., `'explore_nav'.tr()`).

*Example in main.dart:*
```dart
    return MaterialApp(
      title: "app_name".tr(),
      localizationsDelegates: context.localizationDelegates
    )
```

### Verification
After adding a translation:
1.  Run `flutter pub get`.
2.  Run `flutter run`.
<!-- TODO: Maybe we can add a screenshot of the language selection screen -->
3.  Launch the app and change the language from settings ("Profile" -> "Language") to verify that translated texts are shown correctly.