# Weight & Kcal Tracker (PWA)

A lightweight, offline-capable Progressive Web App (PWA) for tracking daily weight, editable food intake (grams, calories, protein), custom foods, walking/running calorie burn, and expected vs. actual weight progress.

## Repository Files

- `index.html` — Complete single-page tracker application (v7 layout).
- `manifest.json` — PWA app manifest for standalone install and theme styling.
- `sw.js` — Service worker for offline caching (`weight-kcal-pwa-v7`).
- `icon.svg` — Custom vector logo and app icon.
- `README.md` — Project documentation and GitHub Pages setup instructions.
- `.gitignore` — Standard ignore rules for local development artifacts.

## Deploy to GitHub Pages

1. Create or open your repository on GitHub (for example, `Sport-_racker`).
2. Upload or push `index.html`, `manifest.json`, `sw.js`, `icon.svg`, and `README.md` to the `main` branch root.
3. In your repository on GitHub, go to **Settings > Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/ (root)**, and save.
5. Open your GitHub Pages URL once published, and use **Add to Home Screen** / **Install App** in your browser to install it as a PWA.

## Data Storage

All profile settings, custom foods, and daily logs are stored locally in the browser (`localStorage`), keeping your data private and available offline.
