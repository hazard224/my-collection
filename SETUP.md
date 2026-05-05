# 📚 My Collection Library — Setup Guide

Your personal library manager is ready! Follow these steps to get everything running for free.

---

## Step 1: Host on GitHub Pages (Free Website)

1. Go to [github.com](https://github.com) and sign in (or create a free account).
2. Click **"New repository"** (the green button).
3. Name it `my-collection` (or anything you like).
4. Set it to **Public** and click **Create repository**.
5. Click **"uploading an existing file"** and drag in your `index.html` file.
6. Commit the file.
7. Go to **Settings → Pages** (in the left sidebar).
8. Under "Branch", select `main` and click **Save**.
9. After a minute, your site will be live at:
   **`https://YOUR-USERNAME.github.io/my-collection`**

That's your free, permanent website! Bookmark it on your phone.

---

## Step 2: Set Up Google Sheets (Cloud Storage)

### 2a. Create the Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a **new blank spreadsheet**.
2. Name it "My Collection" (top left).
3. Look at the URL — it will look like:
   `https://docs.google.com/spreadsheets/d/`**`1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms`**`/edit`
4. **Copy that long ID** (the bold part above) — you'll need it in Step 3.

### 2b. Share the Sheet for Writing

1. Click the **Share** button (top right).
2. Click **"Change to anyone with the link"**.
3. Set the role to **Editor**.
4. Click **Done**.

### 2c. Get a Free Google API Key

1. Go to [console.cloud.google.com](https://console.cloud.google.com).
2. Create a new project (click the project dropdown at the top → "New Project").
3. Name it "My Collection" and click **Create**.
4. In the left menu, go to **APIs & Services → Library**.
5. Search for **"Google Sheets API"** and click **Enable**.
6. Go to **APIs & Services → Credentials**.
7. Click **"+ Create Credentials" → API Key**.
8. **Copy the API key** that appears.
9. (Optional but recommended) Click **"Restrict Key"** and under "API restrictions" choose "Google Sheets API" only.

---

## Step 3: Connect Your App to Google Sheets

1. Open your collection website.
2. Click the **⚙️ Settings** button.
3. Paste your **Google Sheet ID** into the first field.
4. Paste your **Google API Key** into the second field.
5. Click **Save Settings**.

Now whenever you click **"☁️ Sync to Sheets"** (in the sidebar or settings), all your items will be written to your Google Sheet as a backup!

---

## Using the App

### Adding Items
- Click **+ Add Item** to manually enter details.
- Click **📷 Scan** to scan a barcode with your phone camera — it will auto-look up books on Open Library!

### Barcode Scanning Tips
- Works best on mobile (use Chrome on Android or Safari on iPhone).
- Hold the barcode steady in the center of the frame.
- Good lighting helps — avoid shadows over the barcode.
- If auto-scan doesn't work, type the ISBN/UPC number manually in the box below the camera.

### Collections
- Books, Movies, Music/CDs, Video Games, Comics & Graphic Novels.
- Use the sidebar to filter by collection type.
- Filter by Status: Owned, Wishlist, Reading, Watching, Playing, Completed.

### Backing Up Your Data
- Click ⚙️ Settings → **Export JSON** to save a backup file to your computer anytime.
- You can also import a previously exported JSON file.
- The Sync to Sheets button sends everything to your Google Sheet.

---

## Your Data

- All data is stored in your **browser's local storage** while you use the app.
- Use **Sync to Sheets** regularly to back up to Google Sheets.
- Use **Export JSON** before clearing your browser data or switching devices.

---

## Updating the App

If you want to update the app in the future, just upload a new `index.html` to your GitHub repository — the website updates automatically within a minute.

---

*Built with ❤️ — no subscriptions, no ads, no monthly fees.*
