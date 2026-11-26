PHD FLOW PROMPT STUDIO — PWA PACKAGE

CONTENTS
- index.html: application with PWA install instructions
- manifest.json: install metadata
- service-worker.js: app-shell caching for offline reopening
- icons/: app icons

DEPLOY WITH GITHUB PAGES
1. Create a new GitHub repository (e.g. phd-flow-prompt-studio).
2. Upload ALL files and the icons folder from this package. Keep index.html, manifest.json and service-worker.js at the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub Pages to publish the HTTPS URL.
5. Open that URL on Android/desktop to install. On iPhone/iPad, open in Safari > Share > Add to Home Screen.

IMPORTANT
- Do not open index.html directly from local file storage if you want PWA installation. It must be hosted over HTTPS (or localhost for testing).
- The prompt generator works in the browser. The uploaded images are handled locally by the page; no upload backend is added.
- Offline caching lets the app shell reopen after its first successful online visit. Browser install prompts and offline behaviour vary by platform.
