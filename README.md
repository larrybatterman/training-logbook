# Training Logbook — iPhone web app prototype

## Deploy with GitHub Pages
1. Create a new GitHub repository named `training-logbook`.
2. Set it to **Public** (GitHub Pages is available free for public repositories). Do not put personal workout data or private documents in this repository.
3. Choose **Add file → Upload files**. Upload the contents of this folder (not the enclosing folder): `index.html`, `manifest.webmanifest`, `service-worker.js`, and `icon-192.png`.
4. Commit the upload to the `main` branch.
5. Open the repository's **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then **Save**.
6. Wait for GitHub to publish the site. The Pages panel will show its URL, usually `https://YOUR-USERNAME.github.io/training-logbook/`.
7. Open that URL on the iPhone and use the browser's **Add to Home Screen** option. Keep using the same Home Screen icon and exact site address.

## Data and privacy
Workout data is stored in browser storage on the device. It is not committed to GitHub or sent to the repository. There is no cloud sync. Use Program → Backup & storage → Export backup regularly. Restore a JSON backup from the same panel. Restoring replaces the data currently on the device. Avoid clearing website data unless you have a recent backup. The hosted app code is publicly viewable if the repository is public; your workout entries are not part of that code.

## Current features
- Starter exercise bank based on the listed home equipment.
- Create/edit workout templates.
- Log independent weight, reps, and optional RIR per set.
- Add/remove sets during a workout; new sets copy the preceding set's values.
- Prefill from most recent performance where available.
- Exercise-specific history and session history.
- Installable PWA metadata and versioned service-worker caching.
- JSON export and restore, plus a storage diagnostic that reports the app address, standalone status, write/read test, and saved-record counts.

The diagnostic is local to this device; it does not upload data. Export backups regularly and keep them somewhere safe.
