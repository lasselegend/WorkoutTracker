# Mid-Machine — standalone workout tracker

## Two profiles (you + your training partner)

There's a profile switcher (pill buttons) right under the title. Tap between
profiles to see separate Log and PR tabs for each person. Tap the pencil icon
next to the pills to rename a profile (e.g. change "Girlfriend" to her actual
name). Each profile's data is stored completely separately.

A single self-contained web app (no build step, no server code needed). Your data
is stored in the browser's local storage on whichever device you use it on.

## Fastest way to run it right now

Just double-click `index.html` to open it in your phone or computer's browser.
It works immediately. The only limitation: "Add to Home Screen" / full offline
support works best once it's served from a real web address (see below), because
phones restrict installing PWAs from local files.

## Put it on the web (free, ~2 minutes) — recommended

### Option A: Netlify Drop (no account needed)
1. Go to https://app.netlify.com/drop
2. Drag the whole `standalone` folder onto the page
3. You'll get a live URL instantly (e.g. `https://random-name.netlify.app`)
4. Open that URL on your phone

### Option B: GitHub Pages
1. Create a new GitHub repo and upload all files in this folder (`index.html`,
   `manifest.json`, `sw.js`, `icons/`)
2. Repo Settings → Pages → set source to the `main` branch, root folder
3. GitHub gives you a URL like `https://yourname.github.io/repo-name/`

### Option C: Vercel
1. https://vercel.com → New Project → drag and drop the folder (or connect the repo)
2. Deploy, then open the given URL

## Install it as an app on your phone

Once it's hosted at a real URL:
- **iPhone (Safari):** open the link → tap the Share icon → "Add to Home Screen"
- **Android (Chrome):** open the link → tap the ⋮ menu → "Install app" (or "Add to Home Screen")

It'll then open full-screen like a native app, work offline, and keep an icon
on your home screen.

## Updating the app after you change the code

The app now checks for new versions automatically (whenever you reopen it or
bring it back to the foreground) and shows a small **"A new version is ready"**
banner with an Update button when one is found — no more manually clearing
caches or reinstalling.

One thing to know: browsers detect a new service worker version by checking if
`sw.js` itself has changed byte-for-byte. So after you push a change to the repo:
- If you edited `index.html` (or anything else) but didn't touch `sw.js`, also
  bump the version string in `sw.js` — e.g. change `const CACHE = 'iron-log-v2';`
  to `'iron-log-v3'`. This one-line change is what tells browsers "something is
  different, go fetch it."
- If you forget, most users will still get the update eventually (browsers
  re-check `sw.js` periodically in the background), just not immediately.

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
