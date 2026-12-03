# MY SOUND CENTERS Invoice Maker — Android PWA

## GitHub Pages deployment
1. Extract this folder.
2. Upload **all contents inside** `my_sound_centers_pwa_android` to the same folder in your GitHub Pages publishing root.
3. Ensure `index.html`, `manifest.webmanifest`, and `service-worker.js` sit together at the publishing root.
4. Keep the `icons` folder and both PNG icons.
5. In GitHub → Settings → Pages, publish from your chosen branch and `/(root)` (or ensure all files are in the configured publishing folder).
6. Wait for GitHub Pages to finish deploying, then open the HTTPS Pages URL in Chrome on the Android phone.

## Install on Android
- Open the website in Chrome.
- Use the visible **Install app** button if Chrome offers it.
- Otherwise open Chrome menu ⋮ → **Install app** or **Add to Home screen**.

## Important notes
- The PWA keeps the existing invoice maker UI and invoice functions from Version 3.
- The service worker caches the app shell. PDF helper scripts are cached after a successful online load; first PDF generation should be tested while online.
- Existing invoice history is browser-local storage on that device. It does not automatically sync to another phone.
- WhatsApp PDF sharing still depends on Android/Chrome's file-sharing support. If the share sheet does not offer WhatsApp, use the downloaded PDF and attach it in WhatsApp.
- Serve over HTTPS (GitHub Pages does this automatically).
