# Iron Log — standalone workout tracker

A single self-contained web app (no build step, no server code needed). Your data
is stored in the browser's local storage on whichever device you use it 

## About your data

- Everything is stored locally in the browser (`localStorage`) — nothing is sent
  to any server.
- Data is tied to that specific browser/device. If you reinstall the browser,
  clear site data, or switch phones, your log won't carry over automatically.
- Want a backup or sync across devices? Let me know — I can add an export/import
  (JSON file) button, or wire it up to a small cloud database if you want true
  cross-device sync.

## Files

- `index.html` — the entire app (markup, styles, logic)
- `manifest.json` — makes it installable as a PWA
- `sw.js` — service worker, enables offline use once hosted
- `icons/` — app icons for the home screen
