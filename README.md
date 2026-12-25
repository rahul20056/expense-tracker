# Expense Tracker

A private expense tracker that runs in your browser and installs on your phone like an app.
Track spending by **group › item**, with quantities (kg, litres, units), **cash or bank**, charts,
CSV/JSON backups, and optional **encrypted sync** between your devices through your own private GitHub repository.

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Lets phones install it as an app |
| `sw.js` | Offline support (updates always arrive when you are online) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon-32.png` | App icons |

Upload **all** of them (not this README, which is optional).

---

## Part 1: Put the app online with GitHub Pages (free)

1. Sign in at https://github.com (create a free account if needed).
2. Click **+ (top right) → New repository**.
   - Name: `expense-tracker`
   - Visibility: **Public** (this repository holds only the app, never your data)
   - Click **Create repository**.
3. On the new repository page click **uploading an existing file**, drag in all the files listed above, then click **Commit changes**.
4. Go to **Settings → Pages**.
   - Under **Build and deployment → Source** choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)**, then **Save**.
5. Wait about a minute. Your app is now at `https://YOUR-USERNAME.github.io/expense-tracker/`. Open it.

## Part 2: Install it on your phone

- **Android (Chrome):** menu (⋮) → **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** Share button → **Add to Home Screen**.

## Part 3: Turn on sync (optional but recommended)

Without sync, your data lives only in that browser. Clearing the site data or losing the phone would lose it.
With sync, every device shows the same data, and the copy in GitHub is **encrypted** with your passphrase.

### 3a. Create a private data repository
1. **+ → New repository**, name it `expense-data`.
2. Visibility: **Private** (the app refuses to connect to a public one).
3. Tick **Add a README file**, then **Create repository**.

### 3b. Create an access key (token)
1. GitHub → your profile picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name: `expense-tracker`. Expiration: for example 1 year (put a reminder in your calendar).
3. **Repository access → Only select repositories →** choose `expense-data` only.
4. **Permissions → Repository permissions → Contents → Read and write.**
5. **Generate token** and copy it now (GitHub shows it once).

### 3c. Connect the app
Open the app → **Sync** tab and fill in:
- **GitHub username**
- **Private data folder name:** `expense-data`
- **Access key:** the token you copied
- **Passphrase:** at least 12 characters for the first device, typed twice.
  **Write it down somewhere safe. It cannot be recovered**, and without it the synced data cannot be read.

Press **Connect and sync**. The badge at the top turns green and shows "Synced".

### 3d. Add your other devices
Open the app on the other phone or computer, go to **Sync**, enter the same username, folder, token and passphrase
(passphrase **once**, leave the repeat box empty). The data on that device is merged with what is in GitHub; nothing is overwritten.

Sync runs when you open the app, when you come back to it, and a few seconds after each change.
Deleted items stay deleted on all devices.

## Balance (how much money you have left)

1. Open the **Balance** tab and enter your current **Cash** and **Bank** balances once. This is your opening balance.
2. From then on every expense you log is **deducted automatically** from the matching balance (cash or bank). The Log tab always shows what is still available.
3. Now and then (for example every evening) open **Balance** and enter what you really have. The app shows what it *expected*, and the **difference** is saved as an adjustment with a reason: Unknown, Money added, Unlogged expenses, Moved between cash and bank, or your own text.
4. The balance you log becomes the new starting point, so later expenses are deducted from it. Every entry is kept in the history with its date and time. Deleting an entry goes back to the one before it.

**Counting cash:** on the Balance tab press **Count notes and coins**, then enter how many of each note and coin you have (or use the + and − buttons). The counted total fills the Cash balance box and the app shows the expected amount and the difference straight away. Nothing is saved until you press **Save balance** and confirm the summary. Use **Show or hide notes and coins** to remove ones you rarely see, such as the ₹2,000 note; that choice is saved with your data, so it is remembered permanently and shared between your devices when sync is on. The breakdown is kept in the balance history.

**Editing and back-dated entries:** every saved balance has an edit (pencil) button. If you later add, change or delete an expense or balance entry dated earlier, the app works the earlier balance entries out again. Any entry whose difference changed shows a notice at the top of the Balance tab (and a small banner on the Log tab) saying what changed. Pick the reason again, or press **The reason is correct**, and the notice goes away. Choosing a different reason in the list also clears it.

**Writing about an expense:** the Log form has a **Write about this expense** box (up to 500 characters, line breaks kept). The text is shown under the entry in Records → Entries and in collection reports, and you can change it later with the pencil button.

**Editing an expense:** in **Records → Entries** (and inside a collection) every entry has a pencil button. It opens the Log form filled in with that entry, so you can change the amount, item, quantity, date, paid-by, note or collection and press **Save changes**. Balances that depend on it are recalculated and flagged for a check if needed. Editing a saved balance also brings back its note and coin counts.

**Drafts:** text you have typed in a tab (Log, Items, Groups, Balance, Sync) stays there when you move to another tab and come back. It is only kept in memory, so refreshing the page clears it.

Records shows a **Balance adjustments** card that adds up the differences per reason for the selected period.

## Collections (a separate report for any set of entries)

A collection gathers entries from different groups into one report, for example everything spent on a picnic or a trip. It never changes your normal group reports.

1. Open **Groups → Collections** and add a collection (for example "Picnic").
2. Tag entries in either of two ways: pick the collection in the **Collection** box while logging an expense, or open **Records → Collections**, choose the collection and press **Add entries** to tick existing entries.
3. **Records → Collections** shows each collection's own report: total, cash and bank, spend by group, top items and its entries. It covers all dates, not just the period selected in Summary.
4. Remove an entry from a collection with the cross on its row. Deleting a collection only removes the label; the entries stay.

Inside a day, **Entries** lists the newest entry first.

## Backup and restore (Records → Backup and restore)

| Button | What it does |
|---|---|
| Backup everything (JSON) | Downloads one file with all your groups, items and expenses. Keep a copy now and then |
| Restore backup | Replaces all current data with a backup file (it asks you to confirm first) |

On a phone this section is collapsed; tap it to open.

**Deleting:** to remove an expense, open **Records → Entries** and tap the bin icon on it. Deleting an expense, item or group always asks for confirmation.

## Updating the app later
In your `expense-tracker` repository choose **Add file → Upload files**, drop the new `index.html`
(same name replaces the old one) and commit. Reload the app twice to see the change.

## Troubleshooting

| Message | Fix |
|---|---|
| "The access key is wrong or has expired" | Create a new token (step 3b) and reconnect |
| "Folder not found" | Check the username and folder spelling, and that the token has access to that repository |
| "The key does not have permission" | The token needs **Contents: Read and write** |
| "This folder is public" | Make `expense-data` private in its Settings |
| "Wrong passphrase" | Type exactly the passphrase from the first device |
| Badge says "Not synced" | Tap it for the reason; sync retries automatically |

Your calorie tracker can live on the same GitHub account. Use a different data repository for each (for example `calorie-data` and `expense-data`).
