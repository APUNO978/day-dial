# Day Dial

A 24-hour day planner that installs on your iPhone or Android Home Screen and works offline.

## Files

| File | What it does |
|---|---|
| index.html | The whole app |
| manifest.webmanifest | Name, icon and full-screen mode for "Add to Home Screen" |
| sw.js | Offline support: keeps a copy of the app on your phone |
| icon-180.png, icon-192.png, icon-512.png | App icons (iPhone, Android) |

## Put it online with GitHub Pages (free)

1. Sign in or sign up at github.com.
2. Click **+** (top right) → **New repository**. Name it `day-dial`, set it to **Public** (Pages is free for public repositories), and click **Create repository**.
3. On the next screen click **uploading an existing file**. Drag in all six files from this folder (not the folder itself) and click **Commit changes**.
4. Go to the repository's **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then **Save**.
5. Wait a minute or two, then refresh. Your link appears at the top: `https://YOUR-USERNAME.github.io/day-dial/`

## Install it on your iPhone

1. Open the link in **Safari**.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open Day Dial from the Home Screen. It runs full screen without Safari's bars, and works offline after the first visit.

## Move your plans across

Plans are saved per website, so the GitHub version starts with the sample week.

1. In the old version: **Settings → Copy Backup**.
2. Send that text to yourself (Notes or email).
3. In the new version: **Settings → Restore from Backup**, paste, and tap **Restore**.

## Updating it later

Upload the changed `index.html` to the repository again (Add file → Upload files) and commit. When you change the app, also change `CACHE = 'daydial-v4'` in `sw.js` to a new name (for example `daydial-v5`) and upload that too, so phones pick up the new version.

## Good to know

- Anyone with the link can open the app, but your plans stay on your own device. Nothing is sent to GitHub.
- Alerts only appear while the app is open. Real background notifications need the Capacitor version.
- Calendar import: Google Calendar → Settings → Import & export → Export, unzip, then Settings → Import Calendar (.ics) in Day Dial.
