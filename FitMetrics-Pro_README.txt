FitMetrics Pro — v1.0
====================

Single-file fitness assessment & tracking app.
- Works in any modern browser (Android, iOS, Windows, Mac)
- Data is stored locally in the user's browser
- Can be added to Home Screen (Android/iOS) or installed as a PWA (HTTPS/localhost)

FILES
-----
1) FitMetrics-Pro_v1.0.html  ← upload this to Gumroad
2) This README (optional for buyers)

QUICK START (BUYERS)
--------------------
Android (Chrome or Samsung Internet)
1. Open the downloaded HTML file.
2. Chrome: ⋮ menu → Add to Home screen → Add.
   Samsung Internet: ≡ menu → Add page to → Home screen → Add.
3. Open it from your home screen. Data saves locally.

iPhone / iPad (Safari)
1. Open the HTML file in Safari.
2. Share icon → Add to Home Screen → Add.

Windows / macOS (Chrome or Edge)
- From an HTTPS link: menu → Install (Chrome/Edge).
- From a local file: Chrome → More tools → Create shortcut… → Open as window → Create.

NOTES
-----
- For a true “Install” prompt and offline caching, the page must load over HTTPS (Gumroad provides this).
- If opened as a local file, users can still “Add to Home screen” and it works offline using local storage.
- To transfer data between devices: use History tab → Export CSV / Import JSON.

PRIVACY
-------
All entries are stored locally on the user’s device in browser storage. No data is sent to a server.

SUPPORT TIPS (you can copy/paste into your Gumroad description)
----------------------------------------------------------------
• If you don’t see an Install button, use Add to Home screen (Android/iOS) or Create shortcut on desktop.
• On Android, Samsung Internet tends to show Add to Home screen more reliably for local files.
• If updating to a newer version, your previously saved data remains on the device.

Changelog
---------
v1.0
- Mobile tab bar made scrollable; History tab no longer clipped
- Single-file build with dynamic manifest + service worker for HTTPS/localhost
- Self-download button and CSV/JSON import/export
