# FINALS RNG — iPhone home-screen app

This is a small installable Progressive Web App (PWA). It works offline after the first load and saves favorite builds in the browser on that device.

## Put it on your iPhone
A PWA must be served from an HTTPS website to install correctly. The easiest free route:

1. Create a GitHub account (if needed) and a new public repository named `finals-rng`.
2. Upload the contents of this folder to the repository root (index.html, manifest.webmanifest, sw.js, icon.svg).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Safari on your iPhone.
6. Tap **Share → Add to Home Screen → Add**.

It will then launch from your home screen in its own app-like window.

## Notes
- Saved builds use local browser storage; they stay on that iPhone/browser and are not synced.
- The equipment lists are a fan-made Season 12 snapshot and may need edits after game updates.
- This is not an official Embark Studios app and is not published in the App Store.
