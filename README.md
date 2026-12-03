# links.calimero.network

Static landing page for **Calimero app links**, deployed to **Firebase Hosting** via GitHub Actions.

## How it works

A shared link looks like `https://links.calimero.network/<app>/<action>?<params>` (e.g. `/com.calimero.chat/join?invitation=…`).

- `index.html` parses the path and looks the app up in the App Registry (`https://apps.calimero.network/api/bundles?package=<app>`). It takes the newest bundle's `links.frontend` and offers **Continue on the web**, passing `<params>` through untouched. The web frontend is never hardcoded, so onboarding or moving an app is a registry change only.
  - App not published → "We don't recognize the app" and a link to calimero.network.
  - App published without a web frontend → says so and links to calimero.network.
  - Registry unreachable → offers a retry.
  - No app in the path, or a `join` link without an `invitation` → redirects straight to calimero.network.
- `404.html` — catch-all (unused in practice; the `firebase.json` rewrite serves `index.html` for any non-file path).

## Deploy (CI — no manual steps)

`.github/workflows/firebase-deploy.yml` deploys on every push to `main` (and a per-PR **preview channel** on pull requests). `firebase.json` sets:
- `appAssociation: "NONE"` so Firebase does **not** auto-generate an app-association file,
- a `** → /index.html` rewrite so `/<app>/<action>` paths reach the landing JS.

### One-time setup (repo secret)

The CI needs a Firebase service-account key:

1. Firebase console → the `links.calimero.network` project → **Project settings → Service accounts → Generate new private key** (downloads a JSON).
2. Repo → **Settings → Secrets and variables → Actions → New repository secret** named `FIREBASE_SERVICE_ACCOUNT`, value = the JSON contents.
3. (Only if the service account spans multiple projects) uncomment `projectId:` in the workflow and set the Firebase project id.

After that, merging to `main` auto-deploys. To deploy by hand instead: `firebase deploy --only hosting` from this directory (needs `firebase login`).
