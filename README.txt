SHADOW STOCK CAR RACING — iPhone PWA starter

Files:
- index.html: playable racing game
- manifest.webmanifest: Home Screen app metadata
- sw.js: offline cache/service worker
- icon-192.png and icon-512.png: app icons

IMPORTANT:
The service worker only works after these files are hosted on an HTTPS website.
Opening index.html directly from Files will let you test the game, but will NOT enable offline caching or Home Screen installation.

Next iPhone setup:
1. Upload the contents of this folder to an HTTPS static host.
2. Open the resulting website in Safari.
3. Load the game once while online and wait for it to finish.
4. Tap Share -> Add to Home Screen.
5. Open the Home Screen icon once, then test in Airplane Mode.

Game progress (bank and upgrades) is saved in browser local storage on this device.
This is an early playable prototype, not a finished commercial NASCAR simulation.
