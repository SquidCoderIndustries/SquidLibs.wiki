## Example Setup for the Translation Manager

To integrate the Translation Manager into your code, you can set it up like this:

```python
from SquidLibs import TransMan, FileMan

# Set the base data path
FileMan.paths['data'] = r"C:\path\to\your\data_dir"  # Update with your data directory path

# Set the language path relative to the data path
FileMan.paths['lang_path'] = r"{FileMan.paths['data']}\\lang"  # Directory for language files

# Set the translation directory based on language code
TransMan.language_code = "Default"  # Set the language code you want to use, e.g., "en" for English
TransMan.translation_dir = f"{FileMan.paths['lang_path']}\\{TransMan.language_code}"

# Load translation files
TransMan.load_all_translation_files()
```

### Key Notes:
1. **Directory Structure:**  
   - `data_dir`: The root directory for your data files.
   - `lang_dir`: The folder within `data_dir` that holds language code folders that hold the translation files for your languages.
   - `language_code`: A string representing the language code (e.g., `"en-US"`, `"Default"`, etc.) that determines which set of translations to load.

2. **Language Files:**  
   The `lang` directory should contain folders for each language code you support and those folders should have translation files that follow the format expected by `TransMan`.