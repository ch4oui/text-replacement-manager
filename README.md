# Text Replacement Manager

I’m a big fan of text replacement and use it heavily. Short triggers save me from typing the same things over and over. They work a bit like tiny functions: type a few characters, get a symbol, phrase, or whole block of text. If you use text replacement to speed up your own workflow, this is for you.

This is a small browser app for browsing, editing, and moving macOS text replacements. Open `index.html` in your browser to use it.

## Bring in your list

Use **Import file** to load a plist or a saved JSON catalog. You can also drag a replacement list directly from macOS Text Replacements into the app.

- **Merge / union** adds new shortcuts and keeps the current entry when a shortcut already exists.
- **Override** replaces the catalog saved in this browser.
- **Save current & override** downloads a JSON copy of the current catalog, then replaces it.

Use **Export macOS .plist** to make a file for System Settings. On my Mac, importing that file merged the entries: existing shortcuts stayed, matching shortcuts were not overwritten, and entries missing from the file were not deleted. That’s what I observed on my setup.

## Your catalog

The app saves edits in your browser and does not upload them. Browser storage is separate for each site address, so a catalog edited from a local file will not automatically appear on the hosted site. Use **Save catalog (JSON)** to keep a copy or move your catalog.

The example shortcuts are part of this public project. Edit or remove them to make the catalog yours.

## A note on length

The word and character counts turn red at 200 words or 1,950 characters. This is a soft warning from my own import experience; the app does not block longer text.

## License

The app and its example entries are available under the MIT License.
