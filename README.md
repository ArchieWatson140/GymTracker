# Iron Log

Personal hypertrophy workout tracker. A self-contained installable web app (PWA).

## Put it on GitHub Pages

1. Create a new **public** repository on GitHub (any name, e.g. `iron-log`).
2. Upload **everything in this folder** to the repository root:
   - index.html
   - manifest.webmanifest
   - sw.js
   - icon-192.png
   - icon-512.png
   - apple-touch-icon.png
3. In the repo go to **Settings > Pages**.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
5. Wait about a minute. Your app is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Add it to your phone

- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the **three-dot menu**, then **Install app**.

It launches fullscreen with the dumbbell icon, works offline, and saves your logs on the device.

## Updating later

Replace `index.html` (and any changed file) in the repo. If you change the app, bump the
cache name in `sw.js` from `iron-log-v1` to `iron-log-v2` so phones pick up the new version.
Your logged history is stored against the page address, so it survives updates.
