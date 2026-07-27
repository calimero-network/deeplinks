# links.calimero.network

Static hosting for **Calimero deep-links** (Apple Universal Links + web fallback), deployed to **Firebase Hosting** via GitHub Actions.

## Contents

- `.well-known/apple-app-site-association` — associates `links.calimero.network` with Calimero Desktop (`BTC39PAGX2.network.calimero.desktop`). A shared link `https://links.calimero.network/<app>/<action>?<params>` opens the app on a device where it's installed + associated (macOS AASA now; Android App Links via `assetlinks.json` later).
- `index.html` — fallback page when no native app intercepts the link. Parses `/<slug>/<action>?<params>`:
  - **no `invitation` payload on a `join` link** → redirects straight to `calimero.network/download` (skips a dead-end screen);
  - otherwise offers **Open in Calimero Desktop** (`calimero://…` — the Windows/Linux bridge, since those OSes can't intercept the https link), **Continue on the web**, or **download**.
- `404.html` — catch-all (unused in practice; the `firebase.json` rewrite serves `index.html` for any non-file path).

## Deploy (CI — no manual steps)

`.github/workflows/firebase-deploy.yml` deploys on every push to `master` (and a per-PR **preview channel** on pull requests). `firebase.json` sets:
- `Content-Type: application/json` on the AASA path,
- `appAssociation: "NONE"` so Firebase does **not** auto-generate its own AASA over ours,
- a `** → /index.html` rewrite so `/<slug>/<action>` paths reach the landing JS.

### One-time setup (repo secret)

The CI needs a Firebase service-account key:

1. Firebase console → the `links.calimero.network` project → **Project settings → Service accounts → Generate new private key** (downloads a JSON).
2. Repo → **Settings → Secrets and variables → Actions → New repository secret** named `FIREBASE_SERVICE_ACCOUNT`, value = the JSON contents.
3. (Only if the service account spans multiple projects) uncomment `projectId:` in the workflow and set the Firebase project id.

After that, merging to `master` auto-deploys. To deploy by hand instead: `firebase deploy --only hosting` from this directory (needs `firebase login`).

## Why Firebase, not GitHub Pages

GitHub Pages serves the extension-less AASA as `application/octet-stream` and can't set a `Content-Type`; Firebase sets `application/json` via `firebase.json`. (The old `.nojekyll` was for the abandoned Pages attempt.)
