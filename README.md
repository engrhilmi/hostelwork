# HostelWorks V8.2 — GitHub Pages

GitHub Pages serves the website only. Firebase handles sign-in, permissions, database, photos and workflow functions. The live website never falls back to local administrator mode.

## Set up

1. Deploy the separate **HostelWorks_V8.2_Firebase_Backend.zip** to your authorised Firebase project first. Follow its README.
2. In Firebase Console → Project settings → General → Your apps, register or select a Web app. Copy its Firebase configuration into `docs/firebase-config.js`, replacing the example object. The public Web config is not a service account key. Never commit credentials, a seed, a backup or a private guide.
3. Create a GitHub repository, e.g. `HostelWorks`, with branch `main`. Extract this package and upload its contents, preserving the `docs/` folder and all filenames. Do not upload the ZIP itself.
4. On GitHub, select Settings → Pages. Under Build and deployment choose **Deploy from a branch** → `main` → `/docs` → Save. The website will be available at `https://YOUR_GITHUB_USERNAME.github.io/HostelWorks/`. Alternatively choose **GitHub Actions** to use the supplied automatic workflow (make sure `.github/workflows/pages.yml` was uploaded). Use one publishing method, not both.
5. In Firebase Authentication → Settings → Authorized domains add `YOUR_GITHUB_USERNAME.github.io` (no https or repository path). Configure the Storage CORS origin **https://YOUR_GITHUB_USERNAME.github.io** exactly; see the backend README.
6. Open the live GitHub Pages URL, sign in with the SA account and test uploads, account permissions, approvals, BOQ amendments and QR Viewer access. Then send users the URL and their assigned credentials separately.

Updates: commit or upload changes to the same branch. GitHub Pages redeploys; existing Firebase records stay in Firebase. If changing backend logic/rules, redeploy the backend separately.

**Keep public files public-safe:** The hosted JavaScript can be inspected by anyone. Actual data permissions must be enforced by the deployed Firebase rules and callable functions. Never include data backups, project seed, credentials, private guides or confidential records in the repository or website. Only publish material approved for external/cloud hosting.

Official setup:
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://firebase.google.com/docs/projects/api-keys
- https://firebase.google.com/docs/auth/faq-and-troubleshooting
