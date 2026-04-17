# CPR Flashcards — PWA

Civil Procedure Rules (England & Wales) flashcard app. Works offline on iPhone as a home screen app.

## Deploy to GitHub Pages (free, takes ~3 minutes)

1. Go to https://github.com and sign in (or create a free account)
2. Click **+** → **New repository**
3. Name it `cpr-flashcards`, set to **Public**, click **Create repository**
4. Click **uploading an existing file** (or drag and drop all four files from this folder):
   - `index.html`
   - `sw.js`
   - `manifest.json`
   - `icon.svg`
5. Click **Commit changes**
6. Go to **Settings** → **Pages** → under Source, select **Deploy from a branch** → branch: **main**, folder: **/ (root)** → **Save**
7. After ~60 seconds, your URL is: `https://YOUR-USERNAME.github.io/cpr-flashcards`

## Install on iPhone (Safari only)

1. Open the URL above in **Safari** (not Chrome)
2. Tap the **Share** button (box with arrow)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add**

The app icon will appear on your home screen. It will open full-screen with no browser chrome, and works **fully offline** after the first load.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app — all cards, logic, and styles |
| `sw.js` | Service worker — caches the app for offline use |
| `manifest.json` | PWA metadata — name, colours, display mode |
| `icon.svg` | Home screen icon |
