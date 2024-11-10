# **TranslationManager Documentation**

## Overview

The `TranslationManager` class is designed to manage translations for your application. It loads translation files for a specific language and provides methods to translate keys to values and vice versa.

## **Classes**

### **1. `TranslationManager`**

This class is responsible for handling the loading and management of translation files. It reads files from a specified language directory and provides translation functionality based on key-value pairs.

#### **Constructor:**
- `__init__(self, language_code)`: Initializes the `TranslationManager` for a specified language.
  - `language_code` (str): The language code (e.g., "en" for English, "es" for Spanish) that specifies the translations to load.

  **Example:**
  ```python
  translation_manager = TranslationManager("en")
  ```

  This initializes a `TranslationManager` instance for the English language.

---

## **Methods**

### **1. `load_all_translation_files`**

This method loads all translation files from the directory for the specified language. It looks for files that end with `_translate.txt`.

- **Usage Example:**
  ```python
  translation_manager.load_all_translation_files()
  ```

  This will load all translation files for the language defined in the `language_code` attribute.

- **Raises:**
  - `FileNotFoundError`: If the language directory is not found.
  - `LanguageLabelMismatchError`: If the language header in a translation file does not match the selected language.
  - `LanguageLabelGenericError`: If the language header is missing or invalid.

### **2. `_load_translation_file`**

This internal method loads a single translation file and validates its language header.

- **Parameters:**
  - `file_path` (str): The full path to the translation file.

- **Raises:**
  - `LanguageLabelMismatchError`: If the language header in the file does not match the specified language.
  - `LanguageLabelGenericError`: If the language header is missing or invalid.

### **3. `translate`**

This method translates a given key using the loaded translations.

- **Parameters:**
  - `key` (str): The translation key to look up.

- **Returns:**
  - A string: The translated value for the key, or the key itself if no translation is found.

- **Usage Example:**
  ```python
  translation = translation_manager.translate("greeting")
  print(translation)  # Outputs the translated value for the "greeting" key
  ```

### **4. `untranslate`**

This method returns the untranslated key for a given value, or the value itself if no match is found.

- **Parameters:**
  - `value` (str): The translation value to look up.

- **Returns:**
  - A string: The untranslated key, or the value itself if no match is found.

- **Usage Example:**
  ```python
  key = translation_manager.untranslate("Hello")
  print(key)  # Outputs the key that corresponds to "Hello" in the translations
  ```

### **5. `setup_translation_manager`**

This utility function helps set up the `TranslationManager` with the language of your choice. It creates a `TranslationManager` instance and loads all translation files.

- **Parameters:**
  - `language_code` (optional, default="Default"): The language code for the desired translations.

- **Returns:**
  - A `TranslationManager` instance with translations loaded for the specified language.

- **Usage Example:**
  ```python
  TransMan = setup_translation_manager("en")
  ```

---

## **Usage Example**

Here’s how you might use the `TranslationManager` in your application:

```python
from SquidLibs import TranslationManager, FileMan

# Set up the base paths for data and language files
FileMan.paths['data'] = r"C:\path\to\your\data_dir"  
FileMan.paths['lang_path'] = r"{FileMan.paths['data']}\\lang"  

# Create the translation manager for a specific language
TransMan = TranslationManager("en")  # Set language to English

# Load all translation files for that language
TransMan.load_all_translation_files()

# Translate a key to its corresponding value
greeting = TransMan.translate("greeting")
print(greeting)  # Outputs the translated text for "greeting" or the key itself if no translation exists

# Untranslate a value to find its corresponding key
key = TransMan.untranslate("Hello")
print(key)  # Outputs the key that corresponds to "Hello" in the translations
```
### **Key Notes:**

- **Directory Structure:**
  - `data_dir`: The root directory for your data files.
  - `lang_dir`: The folder within `data_dir` that holds language code folders (e.g., `en`, `es`, etc.) and the translation files for those languages.
  - `language_code`: A string representing the language code (e.g., `"en-US"`, `"Default"`) that determines which set of translations to load.

- **Language Files:**
  - The `lang` directory should contain folders for each language code you support. Inside each language folder, there should be translation files that follow the expected format (e.g., `en_translate.txt`, `es_translate.txt`).