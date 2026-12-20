# Abedika — Privacy Policy, Terms & Live Circulars Feed

Public GitHub Pages repository for **Abedika** (`com.abedika.app`) by **Shohoj Labs**.

## Live Public Endpoints (GitHub Pages)
- **Landing Page:** `https://shohojlabs.github.io/abedika-privacy/`
- **Privacy Policy (Google Play):** `https://shohojlabs.github.io/abedika-privacy/privacy-policy.html`
- **Terms & Disclaimer:** `https://shohojlabs.github.io/abedika-privacy/terms.html`
- **Auto-Synced Circulars Feed:** `https://shohojlabs.github.io/abedika-privacy/circulars.json`

## Auto-Sync & Firebase Push (FCM HTTP v1)
GitHub Actions runs `sync_circulars.py` automatically every 3 hours (`0 */3 * * *`) to discover active government job circulars on `alljobs.teletalk.com.bd` and direct `*.teletalk.com.bd` portals, remove expired deadlines, keep `https://alljobs.teletalk.com.bd/` pinned at `#1`, and send instant Bangla push notifications to FCM topic `abedika_circulars`.

## Fresh Repo Setup Checklist
1. Enable **Settings → Pages → Source: Deploy from a branch (`main` / `/root`)**.
2. Go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**.
3. Go to **Settings → Secrets and variables → Actions → New repository secret**:
   - Name: `FIREBASE_SERVICE_ACCOUNT_JSON`
   - Value: Paste the full JSON downloaded from **Firebase Console (`Abedika`) → Project Settings → Service accounts → Generate new private key**.
4. Open **Actions → Sync Direct Teletalk Circulars & FCM Push → Run workflow** to trigger the first live sync.
