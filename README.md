# Gorchani Petroleum Service (PWA)

Files (keep them all together in one folder):
index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png

## Put it online once (needed to install)
An app cannot be installed by opening the file directly. It needs an https address.
GitHub Pages is free:
1. Sign in at github.com in Chrome and create a new PUBLIC repository, e.g. gorchani.
2. Add file > Upload files. Select all the app files (unzipped, not the zip). Commit.
3. Settings > Pages > Source: "Deploy from a branch", branch "main", folder "/ (root)". Save.
4. After a few minutes the page shows your address: https://USERNAME.github.io/gorchani/

The code (including the names inside it) is public. Your readings and settings stay on the phone.

## Install on Android
1. Open your address in Chrome with internet on and wait a few seconds.
2. Chrome menu (three dots) > "Add to Home screen" or "Install app" > Install.
3. Open the new icon, then turn on airplane mode and open it again to check offline use.
4. Enter cashier names and fuel rates under Settings.

## Updating later
Edit the files, change "v1" to "v2" in sw.js, and upload again.
Open the app with internet, then close and reopen it.

## Data
Saved with localStorage on this phone only. Clearing Chrome's site data erases it.
