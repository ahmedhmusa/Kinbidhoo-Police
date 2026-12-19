# Kinbidhoo Police

A private app for Kinbidhoo Police Station: incident register, crime statistics, community engagement, and station team.

- **Data stays on the phone.** Nothing is sent to any server. The app makes no outside connections and works offline.
- **Encrypted.** Records are encrypted (AES-256) with a key protected by your passcode. Optional Face ID / fingerprint unlock uses the phone's passkey.
- **Backups** are encrypted files you save yourself (Files, Google Drive, email). They open with the passcode that was in use when they were made.

## Put it on GitHub Pages

### From a computer
1. Sign in at **github.com** → **+** (top right) → **New repository**. Name it e.g. `kinbidhoo-police`. Choose **Public** (free GitHub Pages needs a public repository — your records are never in it, only the app). Click **Create repository**.
2. Click **uploading an existing file**. Drag in **all the files from this folder** (`index.html`, `manifest.json`, `service-worker.js`, the `.png` icons, `.nojekyll`). Click **Commit changes**.
   - `.nojekyll` is a hidden file. If your computer hides it, skip it — the app still works.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)** → **Save**.
4. After about a minute the address appears at the top of that page, e.g. `https://yourname.github.io/kinbidhoo-police/`.

### From a phone
Same steps in the browser at github.com (not the GitHub app). In step 2 tap **Add file → Upload files** and pick the files from where you unzipped them.

## Install on the phone
Open the address in **Safari** (iPhone) or **Chrome** (Android):
- iPhone: **Share → Add to Home Screen**
- Android: **⋮ → Install app** (or Add to Home screen)

Always open it from the Home Screen icon. On iPhone this matters: Safari can clear storage for websites you haven't opened in a while, but Home Screen apps are protected.

## First use
1. **Set Up This Phone** → create a passcode (6+ digits, or a longer passphrase for stronger protection).
2. Enter station details and the Officer in Charge (Team tab).
3. Settings → **Face ID / fingerprint** to turn on passkey unlock (iPhone needs iOS 18+; most recent Android phones work).
4. Settings → **Back up now**, and save the file somewhere other than the phone.

## Important
- **A forgotten passcode cannot be recovered.** The only way back is a backup plus the passcode that was in use when it was made.
- **Back up regularly.** If the phone is lost, broken or reset, the records on it are gone. The app reminds you after 7 days without a backup.
- **Moving to a new phone:** make a backup on the old phone → install the app on the new phone → **Restore from a Backup**.
- **Each phone keeps its own records.** Two phones don't sync. If two officers both use it, choose one phone as the station's record, or move data across by backup/restore (which replaces, not merges).
- **No personal details** in the register — no names, ID card or phone numbers. The app warns if it spots one. Those belong in the official case file.

## Updating the app later
Upload the new `index.html` (and any other changed files) to the same repository — **Add file → Upload files**, then **Commit changes**. Phones pick up the update the next time the app is opened with a connection. Records on the phones are not affected.
