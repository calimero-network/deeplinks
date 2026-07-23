# links.calimero.network

Static hosting for **Calimero deep-links** (Apple Universal Links), served via GitHub Pages.

- `.well-known/apple-app-site-association` — associates `links.calimero.network` with the Calimero Desktop app (`BTC39PAGX2.network.calimero.desktop`). A shared link `https://links.calimero.network/<app>/<action>` opens the app when installed.
- `index.html` / `404.html` — fallback page when the app isn't installed: parses `/<app>/<action>`, offers "continue on the web" or "download".
- `.nojekyll` — lets GitHub Pages serve the `.well-known/` directory.

Any path other than the AASA serves the fallback page (via `404.html`).
