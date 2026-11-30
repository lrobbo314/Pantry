# Pantry app — project notes

A phone web app for tracking how full pantry items are and building a shopping list from them. It's for one person, and all data stays on her phone.

## Files
- `index.html`: the whole app (HTML, CSS and JS in one file)
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`: what makes it installable on the home screen

## Hosting (free, on GitHub Pages)
1. Create a new GitHub repo (it can be private if you have a paid plan; otherwise make it public, since there's nothing secret in the code).
2. Upload all five files to the root of the repo.
3. Go to Settings → Pages → Source: "Deploy from a branch", then pick `main` and `/ (root)`.
4. After a minute it's live at `https://<username>.github.io/<repo>/`. The camera needs HTTPS, which Pages provides.

## Installing on her phone
- **iPhone:** open the link in Safari → Share → Add to Home Screen. Allow the camera the first time.
- **Android:** open it in Chrome → ⋮ menu → Add to Home screen / Install app.

## How it works
- **Scan:** point the camera at a barcode. Known items show 4 buttons (Out / Low / Half / Full), and one tap saves. Unknown barcodes are looked up on Open Food Facts (free, no API key). If it isn't found, she types the name once and it's remembered.
- **Restock mode:** while unloading groceries, scanning a known item sets it to Full with no extra tap.
- **Pantry:** every item grouped by aisle. Tap a level to change it, or tap the name to edit it (name, size, aisle, and when it should go on the list). "+ Add" is for items with no barcode, like produce.
- **List:** everything at or below its list level, which is Low by default (Coffee could be set to "Half or less", for example). Checking an item off sets it back to Full, and there's an Undo. "Share or copy list" sends it as text.
- **Back up / Restore:** saves the data as a JSON file. Browser storage is durable but not guaranteed, so back up now and then.

## Data model (localStorage key `pantry.v1`)
`{ items: { [id]: { id, code|null, name, brand, size, aisle, img, level 0-3, at 0-2, updated } } }`
Levels go 0 Out, 1 Low, 2 Half, 3 Full. An item is on the list when `level <= at`.

## Status
- v1 (2026-11-30): scan, lookup, levels, pantry, list, backup. Tested in a headless browser except for the camera and the live lookup, which need a real phone.

- v1.1 (2026-11-30): scanner rewritten. It uses the phone's built-in BarcodeDetector where available (Android Chrome) and falls back to html5-qrcode reading the full frame (iPhone). The guide box now matches the view, and there's a flashlight button where the phone supports it. QR codes are ignored on purpose, since only product barcodes look anything up.

## Ideas for later
- "Usual quantity" per item, shown on the list
- Custom aisle order matching her store
- A Spanish/Portuguese UI toggle
