# Training Logbook — iPhone web app prototype

## Deploy with GitHub Pages
1. Create a new GitHub repository named `training-logbook`.
2. Set it to **Public** (GitHub Pages is available free for public repositories). Do not put personal workout data or private documents in this repository.
3. Choose **Add file → Upload files**. Upload the contents of this folder (not the enclosing folder): `index.html`, `manifest.webmanifest`, `service-worker.js`, and `icon-192.png`.
4. Commit the upload to the `main` branch.
5. Open the repository's **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then **Save**.
6. Wait for GitHub to publish the site. The Pages panel will show its URL, usually `https://YOUR-USERNAME.github.io/training-logbook/`.
7. Open that URL in Safari on the iPhone. Tap **Share → Add to Home Screen**.

## Data and privacy
Workout data is stored in the browser's local storage on the device. It is not committed to GitHub or sent to the repository. However, this first prototype does not yet include cloud sync or backup/restore. Avoid clearing Safari website data until backup/export is added. The hosted app code is publicly viewable if the repository is public; your workout entries are not part of that code.

## Current features
- Starter exercise bank based on the listed home equipment.
- Create/edit workout templates.
- Log independent weight, reps, and optional RIR per set.
- Add/remove sets during a workout; new sets copy the preceding set's values.
- Prefill from most recent performance where available.
- Exercise-specific history and session history.
- Installable PWA metadata and basic offline caching.

This is an early prototype. Data export/import, cloud sync, richer charts, and more robust data protection remain future improvements.
