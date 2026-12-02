# India Reading Challenge — PWA

This package adds installability and basic offline app-shell caching to the existing website.

## Deploy
Upload the contents of this folder to the same Cloudflare Pages project/root directory:
- `index.html`
- `config.js` (the existing Supabase browser configuration)
- `manifest.webmanifest`
- `service-worker.js`
- `icons/`

Do not rename or remove `config.js`. No Supabase schema, account, or database changes are required.

## Install
- Android/Chrome: open the deployed website and choose **Install app** or **Add to Home screen**.
- Desktop Chrome/Edge: use the install icon in the address bar or browser menu.
- iPhone/iPad: open in Safari, tap Share, then **Add to Home Screen**.

## Offline behavior
The service worker caches the app shell and icons. Previously cached app files can open offline, but signing in, loading community data, and saving books still require internet. Supabase API/auth responses are intentionally not cached.

## Important
Service workers and PWA installation require HTTPS (Cloudflare Pages provides HTTPS). After deploying, open the website once while online so the browser can install the service worker and cache the app shell.
