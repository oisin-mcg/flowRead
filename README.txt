# FlowRead deploy-ready package

## What is included
- `index.html` — main app
- `manifest.json` — installable PWA metadata
- `service-worker.js` — offline caching shell
- `icons/` — app icons

## Easiest deployment options

### GitHub Pages
1. Create a new GitHub repository.
2. Upload everything from this folder to the repo root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/root`.
6. Save. GitHub will publish a public URL.

### Cloudflare Pages
1. Create a new Pages project.
2. Upload this folder or connect a Git repo.
3. Framework preset: **None**
4. Build command: leave empty
5. Output directory: `/`
6. Deploy and share the generated URL.

## Notes
- PDF and EPUB parsing rely on CDN-hosted libraries, so the first load needs internet access.
- The app now saves WPM, pasted text, and reading position in local storage.
- Once hosted over HTTPS, supported browsers can install it to desktop or home screen.

## Recommended next polish
- Replace CDN libraries with bundled local copies for stronger offline support.
- Add a reset-progress button and a resume banner.
- Add a file-open shortcut for mobile browsers that support it.
