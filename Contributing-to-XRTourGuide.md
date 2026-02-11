# Authoring platform

## Contributing
We welcome contributions from the community! Whether you're fixing bugs, adding features, or improving documentation, your help is appreciated.

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## Code Guidelines

### Django Best Practices

* Follow [PEP 8](https://pep8.org/) Python style guidelines
* Use meaningful names for models, views, and variables
* Keep views thin - move business logic to models or services
* Use Django's class-based views when appropriate
* Write docstrings for classes and complex functions
* Test with both development server and production-like environments

### Models
* Use appropriate field types and validators
* Add `verbose_name` and `help_text` for admin clarity
* Implement `__str__()` methods for readable object representations
* Use model Meta options for ordering and permissions

### Views
* Keep views focused on request/response handling
* Use Django's generic views when possible
* Handle errors gracefully with proper HTTP status codes
* Validate user input thoroughly

### Templates
* Follow Django template best practices
* Use template inheritance to avoid duplication
* Keep logic minimal in templates
* Use template tags and filters appropriately

---

## Translation Guide

The authoring platform supports multiple languages through Django's internationalization framework. The base language is currently Italian (`it`).

### File Structure

Translations are managed using `.po` files located in:
- `locale/{LANGUAGE}/LC_MESSAGES/django.po` (Python/template translations)
- `locale/{LANGUAGE}/LC_MESSAGES/djangojs.po` (JavaScript translations)

### Translation Script

A Python script (`translate_strings.py`) is provided in the root directory to automate the translation process.

### How to Add a New Language

1. **Modify the translation script:**
   Open `translate_strings.py` and change the language code at the top of the file:

   ```python
   LANGUAGE = "it"  # Change to your target language (e.g., "es", "fr", "de")
   ```

   Common language codes:
   - Spanish: `es`
   - French: `fr`
   - German: `de`
   - Portuguese: `pt`
   - Japanese: `ja`
   - Chinese: `zh`

2. **Run the full translation workflow:**

   ```bash
   python translate_strings.py --full
   ```

   This automated workflow will:
   - **Extract** all translatable strings from your Python and template code
   - **Translate** missing strings automatically using Google Translate
   - **Compile** the translations into binary `.mo` files ready for use

### Script Features

The translation script includes several intelligent features:

- **Placeholder Preservation**: Automatically preserves placeholders like `%(name)s`, `{variable}`, `${template}`, and `{{ django_var }}`
- **Smart Translation**: Skips already translated strings (unless `--force` is used)
- **Placeholder Repair**: Fixes broken placeholders in existing translations
- **Fuzzy Flag Removal**: Cleans up fuzzy flags from auto-generated entries
- **Statistics**: Provides detailed statistics on translated, repaired, and skipped entries

### Manual Refinement

While the script uses Google Translate for automation, **it's highly recommended to review and refine the translations** for:
- Context-specific accuracy
- Cultural appropriateness
- Technical terminology
- Tone and style consistency

You can edit the `.po` files directly using:
- A text editor
- Online platforms

### Important Notes

**Requirements:**
- Internet connection (for Google Translate API)
- Python package `googletrans==4.0.0-rc1` or compatible version
- Python package `polib` for `.po` file manipulation

**Best Practices:**
- Always review auto-translated strings before deploying to production
- Test the application in the new language
- Pay special attention to strings with placeholders
- Consider cultural differences (date formats, units, idioms)

### Verification

After adding a translation:

1. **Restart your Django server**
   ```bash
   docker restart xr_tour_guide
   ```

2. **Change the language** in one of these ways:
   - Update your browser's language settings
   - Use Django's language switcher (if implemented)
   - Add `?lang=es` to the URL (if using language parameter)

3. **Verify translations** throughout the application:
   - Check all pages and forms
   - Test error messages
   - Verify email templates (if applicable)
   - Check admin interface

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