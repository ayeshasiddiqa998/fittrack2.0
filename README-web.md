# FitTrack — web edition

A calorie, nutrition, water, weight and step tracker that runs entirely in your browser.
One file (`index.html`), no install, no account, no server, no ads.

## Use it
Open the live page (GitHub Pages): `https://YOUR-USERNAME.github.io/REPO-NAME/`
On a phone, choose **Add to Home Screen** to use it like an app.

## Features
- Food diary with breakfast / lunch / dinner / snacks, macros, favourites, recents and your own foods
- Large built-in food list including many Pakistani and South-Asian dishes (values are typical estimates)
- Calorie goal using the calculator.net-style method: maintenance (Mifflin-St Jeor × activity) with a
  0.25 / 0.5 / 1 kg-per-week pace. The 250 / 500 / 1000 kcal-per-day mapping is an approximate convention.
- Water tracker, weight log and charts, daily and weekly progress
- Steps from the phone's motion sensor while the page is open, plus manual steps
- Light and dark themes in an ocean-blue palette
- Export / import backups (JSON) and CSV exports

## Privacy
Everything is stored in your browser's `localStorage` on your own device. Nothing is uploaded.
The only network requests are the Manrope font from Google Fonts and, if you scan a barcode,
a lookup on Open Food Facts. Clearing your browser's site data erases your diary, so export a backup now and then.

## Limits
- It is not a background pedometer: browsers only count steps while the page is open and permitted.
- All nutrition and calorie figures are estimates, not medical advice.
- Barcode scanning needs internet and a browser that supports it.

## Host it yourself
Upload `index.html` to a GitHub repository, then **Settings → Pages → Deploy from a branch → `main` / root**.
