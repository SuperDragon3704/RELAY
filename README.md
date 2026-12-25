# Relay PWA

## Deploy to GitHub Pages
1. Create a GitHub repository (for example, `relay`).
2. Upload **all four files** in this folder to the repository root:
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `icon.svg`
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select your branch (usually `main`) and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the HTTPS Pages URL.

## Install
- Desktop Chrome/Edge: use the Install icon in the address bar, or the Install app button in Relay.
- Android Chrome: browser menu → Install app / Add to Home screen.
- iPhone/iPad: open the HTTPS site in Safari → Share → Add to Home Screen.

## Important limits
- GitHub Pages can host this static PWA and its offline app shell.
- It cannot run the secure server-side work needed for real social publishing or safely store platform OAuth secrets.
- Publishing to Instagram, TikTok, YouTube, etc. still needs a separate backend/API service and each platform's approval/authorization.
- The current app's drafts/history use browser localStorage. They stay in that browser/device; this PWA update does not add cloud sync.
- Uploaded media previews use temporary browser object URLs and are not preserved after a page reload.
