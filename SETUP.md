# Meal Planner: setup

Your web address will be **https://shacheeswadia.github.io/meal-planner/**

## 1. Put it on GitHub Pages (about 10 minutes, easiest on a laptop)

1. On github.com, click **New repository**. Name it `meal-planner`, make it **Public**, and don't add a README. Click **Create repository**.
2. Click the link **uploading an existing file**.
3. Unzip `meal-planner.zip`. Open the unzipped folder, select everything inside it (including the `icons` folder) and drag it onto the GitHub page. Don't upload the zip itself.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Set Source to **Deploy from a branch**, Branch to **main**, Folder to **/ (root)**, and click **Save**.
6. Wait about a minute, then open https://shacheeswadia.github.io/meal-planner/

## 2. Install on your phone

Open the address above in your phone's browser. Type or paste it; don't tap it inside the Claude app.

- **Android (Chrome):** tap ⋮, then **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** tap Share, then **Add to Home Screen**.

Open it from the new **Meals** icon. It opens full-screen and works offline.

## 3. Bring your meals across

In the app, go to **Settings → Backup file → Import backup** and choose `meal-planner-backup-2026-12-17.json` (sent separately; it is not in this zip and should not go on GitHub). The file has to be on the phone; send it to yourself by email or Drive.

## 4. Switch on Google Drive sync

You can reuse the Google Client ID you made for the Activity Planner, since both apps live on https://shacheeswadia.github.io.

1. Open `config.js` in your **activity-planner** repository on GitHub and copy the Client ID.
2. In your **meal-planner** repository, open `config.js`, click the pencil icon, paste the ID between the quotes after `googleClientId:`, and click **Commit changes**.
3. Wait a minute, open the app, go to **Settings → Google Drive sync → Connect Google Drive**, and allow access.

What this does:

- Your data is kept in a hidden file in your own Google Drive that only this app can open. A **Meal Planner log** Google Sheet with every planned meal by date also appears in your Drive.
- Changes sync a few seconds after you make them. If two devices change the same thing, the most recent change wins.
- Google sign-in lasts about an hour. If it has run out, the top right says **Tap to sign in to Drive**; one tap fixes it.
- On another device, install the app and tap **Connect Google Drive**: everything comes across.

If Google shows an error about access when you connect, open Google Cloud Console → **Google Auth Platform → Data access**, click **Add or remove scopes**, tick `.../auth/drive.file` (and `.../auth/drive.appdata` if it isn't there already), and save.

## Updating the app later

Upload the new files to the same repository over the old ones. Keep your own `config.js` (don't overwrite it with an empty one). Your data is not in the repository, so updates never touch it.
