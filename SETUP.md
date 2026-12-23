# TaxVault MY – one-time setup (about 10 minutes)

The app is one file (`index.html`). To open it on your **PC and phone** and connect your **Google Drive**, you do two things once:

1. Put the file online (free, GitHub Pages)
2. Create a Google "Client ID" so the app can talk to your Drive

---

## 1. Put the app online (GitHub Pages)

1. Go to https://github.com/new
2. Repository name: `taxvault` → choose **Private** if you have GitHub Pro, otherwise **Public**
   (Public is OK: the page holds **no data**. Your numbers and documents live only in your Google Drive.)
3. Click **uploading an existing file**, drag in `index.html`, click **Commit changes**.
4. Go to **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → **Save**.
5. After ~1 minute your link appears, e.g. `https://YOUR-NAME.github.io/taxvault/`
   Write this down – it's your app address (step 2 needs it).

## 2. Create a Google Client ID

1. Open https://console.cloud.google.com/ and sign in with the Google account whose Drive you want to use.
2. Top bar → project picker → **New project** → name `TaxVault` → **Create** → select it.
3. Menu → **APIs & Services → Library** → search **Google Drive API** → **Enable**.
4. Menu → **APIs & Services → OAuth consent screen** (may show as "Google Auth Platform"):
   - App name `TaxVault`, your email as support email → User type **External** → Create.
   - **Audience / Test users** → **Add users** → add your own Gmail address.
     (Keep the app in **Testing** mode – only you can use it. No Google review needed.)
   - **Data access / Scopes** → add `.../auth/drive.file` (only files this app creates).
5. Menu → **APIs & Services → Credentials → Create credentials → OAuth client ID**
   - Application type: **Web application**
   - **Authorised JavaScript origins** → add:
     - `https://YOUR-NAME.github.io`  (from step 1, no `/taxvault` at the end)
     - `http://localhost:5175`  (optional, for testing on PC)
   - Leave redirect URIs empty → **Create**.
6. Copy the **Client ID** (ends with `.apps.googleusercontent.com`).

## 3. Connect

1. Open your app link → **Settings** → paste the Client ID → **Connect Google Drive**.
2. Google warns *"Google hasn't verified this app"* – that's normal for your own private app → **Continue**.
3. Done. A `TaxVault/2026/` folder appears in your Drive.
4. On your phone: open the same link → Settings → paste the same Client ID → Connect.
   Tip: in Chrome / Safari use **Add to Home screen** so it opens like an app.

## Folder layout in your Drive

```
TaxVault/
  2026/
    data.json            ← all numbers (auto-saved)
    Payslips/            2026-01_Payslip.pdf …
    EA Form/
    Receipts/
      Lifestyle/  Medical (self, spouse, child)/  SSPN net savings/ …
    Other/
```

Keep everything for **7 years** – LHDN can ask for it during an audit.

## Notes
- The Client ID is not a secret; it only works from the addresses you listed in step 2.5.
- "Testing" mode sign-ins expire after 7 days; the app just asks you to tap Connect again.
- Disconnecting the app never deletes your Drive files.
