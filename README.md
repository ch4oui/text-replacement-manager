# Text Replacement Manager

A static browser app for editing macOS text replacements. The example catalog loads first. No framework, build step, account, or app server is required.

## What the app stores

The app saves each visitor's catalog in that browser's local storage. It has no feature that uploads replacement text to a server. The 21 starter examples are embedded in `index.html`, so visitors can inspect and copy them. The starter set intentionally includes a contact example with an email address.

A catalog saved from the Desktop copy may not appear when the hosted site opens. Browsers keep local storage separate by site address. Use **Save catalog (JSON)** to keep a catalog file and import it where needed.

## Use the app

1. Open `index.html` locally or open the GitHub Pages site.
2. Edit a shortcut, expansion, or note. Changes save in the current browser.
3. Import a list with **Import file**. On the author's Mac, dragging the list directly from macOS Text Replacements into the page also worked.
4. Choose an import action:
   - **Merge / union** adds new shortcuts and keeps the current browser entry when a shortcut matches.
   - **Override** replaces the browser catalog with the imported list.
   - **Save current & override** downloads the current catalog as JSON, then replaces it.
5. Choose **Export macOS .plist** to download a plist for macOS Settings.

## Importing into macOS Settings

On the author's Mac, dragging the exported plist into **System Settings → Keyboard → Text Replacements** merged the list. Existing shortcuts stayed; matching shortcuts were not overwritten, and shortcuts missing from the plist were not deleted. To replace the Mac's whole list, remove its existing rows in Settings before importing. This behavior is based on the author's test and may vary across macOS versions.

## Length warning

Red word and character counts are soft warnings from the author's import experience. They appear at 200 words or 1,950 characters. They do not block editing or export.

## License

The MIT License applies to the app and all 21 included example entries. This includes the sample prompts and contact example.
