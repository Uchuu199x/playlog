# PLAYLOG — GitHub Pages Edition

A static, GitHub Pages-compatible game and visual novel tracker. It uses IGDB for video games and VNDB for visual novels. Your collection is stored in your browser's local storage and can be exported as JSON.

## 1. Publish on GitHub Pages

1. Create a GitHub repository named `playlog`.
2. Upload **the contents of this folder** to the repository root (not the enclosing folder).
3. Make sure the workflow file `.github/workflows/pages.yml` is included.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment → Source**, select **GitHub Actions**.
6. Push/commit to the `main` branch. The workflow publishes the site.
7. Open the URL shown in **Settings → Pages** (usually `https://YOURNAME.github.io/playlog/`).

No Node.js server or build step is needed for GitHub Pages.

## 2. VNDB search

VNDB search is called directly from the browser using its public Kana API. It should work as soon as the deployed site is online, subject to VNDB availability and rate limits.

## 3. Enable IGDB search (recommended)

IGDB requires Twitch app credentials. Do **not** put the Twitch client secret in `config.js`, `app.js`, GitHub Pages files, or any public repository. Instead, deploy the small Cloudflare Worker included in `worker/index.js`.

### Create the Worker

1. Create a free Cloudflare account and open **Workers & Pages**.
2. Create a Worker, for example `playlog-igdb`.
3. Replace its starter code with the contents of `worker/index.js`, then deploy.
4. In the Worker settings, add these **secrets**:
   - `TWITCH_CLIENT_ID`
   - `TWITCH_CLIENT_SECRET`
5. Add a plain-text variable `ALLOWED_ORIGIN` with your exact GitHub Pages origin, for example `https://YOURNAME.github.io`. (If your project uses a custom domain, use that origin instead.)
6. Redeploy if prompted.

Create Twitch credentials at https://dev.twitch.tv/console/apps. The app's OAuth redirect URL can be `http://localhost` if Twitch requires a URL for the app setup; the client-credentials flow used here does not use a browser redirect.

### Connect the Worker to PLAYLOG

Edit `config.js` and set the Worker URL:

```js
window.PLAYLOG_IGDB_WORKER_URL = "https://YOUR-WORKER.YOUR-SUBDOMAIN.workers.dev";
```

Commit the change and wait for GitHub Pages to redeploy. Search **All databases** will then query IGDB and VNDB.

**Security note:** the Worker keeps your Twitch secret server-side. Restrict `ALLOWED_ORIGIN` to your GitHub Pages origin. The Worker is still a public endpoint, so consider adding rate limiting if you share the site widely.

## Data and privacy

- Library entries, ratings, hours and notes are saved in the current browser's local storage.
- Your library does not automatically sync between browsers or devices.
- Use the download icon in the top bar to export a JSON backup.
- Clearing browser site data can erase the local library. Export backups regularly.
- No login or cloud database is included in this static edition.
- The site only reads catalog metadata; it does not edit IGDB or VNDB records.

## Project files

- `index.html`, `style.css`, `app.js`: static website
- `config.js`: public endpoint configuration (safe to publish)
- `worker/index.js`: Cloudflare Worker source for secure IGDB access
- `.github/workflows/pages.yml`: automatic GitHub Pages deployment

## Troubleshooting

- **VNDB fails:** check browser console/network, and try again later; the API may rate-limit requests.
- **IGDB says proxy not configured:** deploy the Worker and set its URL in `config.js`.
- **IGDB says origin not allowed:** set `ALLOWED_ORIGIN` to the exact origin shown in your browser address bar, without a trailing slash, then redeploy.
- **Page shows 404:** check that GitHub Pages is set to use GitHub Actions and the workflow completed successfully.
