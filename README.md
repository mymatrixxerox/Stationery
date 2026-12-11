# Matrix Stationery & Xerox — Billing App

A free, mobile-friendly billing and inventory app for the shop. It is one web app (`index.html`),
hosted on GitHub Pages and synced live across phones and computers with Firebase (free Spark plan).

---

## 1. What the app does

**Top bar (every screen):** shop logo and name, **Refresh** (reload the latest data), **Logout**, and **Settings** (Admin only).
**Bottom menu:** Dashboard · Items · Inward · Bill · Reports (Items and Inward are Admin only).

| Screen | What you can do |
|---|---|
| **Dashboard** | Items sold today, revenue today, low-stock list, quick buttons for *Start Billing* and *Add Item* (Admin). Updates live when any device makes a sale. |
| **Items** (Admin) | Add, edit and delete items with a photo (camera or gallery), Stock Rate, MRP, category, sub-category and stock quantity. Duplicate item names are blocked. Changing a Stock Rate or MRP is logged for the Price Change Report. Use **Mark as Inactive** (reason required) for items you no longer sell, and **Reactivate** to bring them back; the **Active / Inactive** buttons above the list switch between the two. |
| **Inward** (Admin) | Add received stock to an existing item (today's date is filled in). Entries are listed day by day with a date picker. Deleting an entry needs a reason; it also takes that quantity back out of stock. |
| **Bill** | Pick items, type the quantity directly or use + / −, choose a **Bill Date** (defaults to today, no future dates), add an **Other Transaction** (free-text description + amount, no stock), apply a **Discount** (₹ or %), total is rounded to the nearest rupee. |
| **Pay Now** | **Cash**, **Online** (shows your QR, then confirm), or **Partial Pay** (enter what is paid now and how; the balance stays pending). Then *Generate Invoice* or *Start New Bill*. |
| **Reports** | See section 4 below. |

### Invoices (PDF, A4)
- Opens a *Bill To* form (name, phone, address, all optional) and downloads the PDF.
- Automatic invoice numbers: `INV-00001`, `INV-00002`, … (shared across all devices).
- Shows logo, shop name, address, phone and email, the item table, subtotal / discount / round-off when used, and the total.
- Partial payments show **Paid** and **Pending** in bold red.
- Tamil text (item names, customer name and address) prints correctly. Amounts are written as `Rs.`.
- Invoices can be regenerated later from Reports (🧾 button on a bill).

---

## 2. Logins and roles

The app opens on a login screen. Choose **Admin** (password only) or **User** (login name + password).

| | Admin | User |
|---|---|---|
| Default login | password `1234` | name `user`, password `1234` |
| Dashboard, Bill, Reports | Yes | Yes |
| Items, Inward, Settings | Yes | No |
| Mark an item inactive / reactivate it | Yes | No |
| Cost, Profit, Stock Rate (screen and CSV) | Yes | Hidden |
| Delete bills / Other Transactions | Yes | No |
| Price Change, Payment-wise, Inward Stock reports | Yes | No |
| Settle a pending partial payment | Yes | Yes |

**Change the default passwords straight away:** Settings → *Login Accounts* (Admin password, User login name, User password; each password is 4 digits).
You stay signed in for the browser session. The **Logout** icon asks for confirmation, clears the cached data and returns to the login screen.

---

## 3. Setup (one time)

### Files to upload to GitHub (same folder)
- `index.html` — the app
- `manifest.json` — lets you add the app to the home screen
- `sw.js` — loads the newest version of the app whenever you are online
- `README.md` — this file (optional, just for reference)

### A. Firebase console (about 5 minutes)
Go to https://console.firebase.google.com → project **my-matrix-xerox**.

1. **Firestore:** *Build → Firestore Database → Create database* → production mode → a region near India (for example `asia-south1`).
2. **Storage:** *Build → Storage → Get started* (default settings).
3. **Anonymous sign-in:** *Build → Authentication → Get started → Sign-in method* → enable **Anonymous**. This is the most common reason for "Could not connect".
4. **Rules** — paste these and click **Publish** on each (typing is not enough).

Firestore → *Rules*:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
Storage → *Rules*:
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
These rules cover every collection the app uses, so nothing more is needed when features are added. The Firebase `apiKey` in the code is not a secret; the rules are what protect your data.

### B. GitHub Pages
1. Create a repository (for example `matrix-billing`) and upload `index.html`, `manifest.json` and `sw.js` to its root.
2. *Settings → Pages* → Deploy from a branch → `main` / `root` → Save.
3. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

### C. Add to the phone's home screen
- **Android (Chrome):** menu (⋮) → *Add to Home screen* / *Install app*.
- **iPhone (Safari):** Share → *Add to Home Screen*.

### D. First setup inside the app (Admin)
1. **Settings (⚙️):** shop name, address, phone, email, logo (the Matrix logo is built in until you upload one), low-stock threshold, colour theme, **passwords**, and your **payment QR** image.
2. **Items → ＋:** add your products.
3. **Bill:** you are ready to bill.

---

## 4. Reports guide

Use **Daily** (one date) or **Monthly** (a From Date and To Date range of your choice).

**Always shown (both roles)**
- *Items Sold, Revenue, Discount Given* cards. Admin also sees *Cost* and *Profit*.
- **Low Stock Report** — items below the threshold right now, with CSV download.
- **Pending Payments** — every bill with a balance due, across all dates, oldest first. Tap the **date** or **Pay ›** to open the payment screen, which shows the bill date, the items, what was already paid, and the balance. Choose Cash or Online and tap **Mark as Fully Paid**.
- **Bills in this period** — time, items, discount, total, mode and status (Paid / Partial). Buttons: 🧾 invoice, 💰 settle a partial bill, 🗑 delete (Admin; puts the stock back).
- **Other Transactions** — with a 🗑 delete for Admin. Deleting removes that line and recalculates the bill. If it was the only line, the whole bill is removed.
- **Download Sales Report (CSV)** — Admin's file includes Stock Rate; User's does not.

**Monthly (date range) only**
- **Item-wise Report** — pie chart plus a table of quantity, amount and share, with CSV (both roles).
- **Price Change Report** — old and new Stock Rate / MRP with the difference, with CSV (Admin).
- **Payment-wise Report** — bills and amount per payment mode, the Cash and Online bill counts, with **CSV and PDF** (Admin).

**Admin only:** **Download Inward Stock Report (CSV)** for the selected period.

CSV files open correctly in Excel, including Tamil text. Download them again if an older file shows garbled characters.

---

## 5. Updating the app
1. Replace `index.html` (and `sw.js` / `manifest.json` if they changed) in your GitHub repository.
2. Wait about a minute, then tap the **Refresh** icon in the app. If you still see the old version, close and reopen the app.
3. The home-screen icon name comes from `manifest.json` at the moment you install it. To change it, edit `name` / `short_name` there, then remove and re-add the icon on the phone.

---

## 6. Good to know
- **Revenue** is the full bill total after discount and round-off. A partly paid bill counts in full; the unpaid part is tracked under Pending Payments.
- **Dates use UTC.** Between 12:00 AM and about 5:30 AM India time, the app's "today" is still the previous day, so bills made in those hours get yesterday's date. Normal shop hours are not affected.
- **Invoice heading:** the PDF always prints "Matrix Stationery & Xerox" as the shop name. Changing *Shop Name* in Settings changes the top bar and browser tab title, not the PDF heading. The address, phone, email and logo on the PDF do follow Settings.
- **Login is a convenience lock, not strong security.** The passwords are stored in your Firebase database and checked in the browser, and anyone who can open the app is signed in to Firebase. This is fine for trusted staff on a shop tool, but do not rely on it to keep data from a determined person.
- **Inactive items** cannot be billed or restocked and are left out of low-stock alerts. Their stock count, past bills and reports stay as they were. The reason is shown on the item (Items → Inactive). An inactive item's name still counts as taken, so it can't be added again; reactivate it instead.
- **No GST** is applied; the MRP is the selling price. Currency is ₹.
- The app needs an internet connection to save and sync. Closing or going back asks "leave this page?" (the wording is set by the browser); choose Cancel to stay.
- Tamil text on an invoice is drawn as a picture, so it cannot be selected or copied from the PDF. The phone needs internet when generating it, to fetch the Tamil font.

---

## 7. Troubleshooting

| Message or problem | What to check |
|---|---|
| **"Could not connect"** on the login screen | Firebase → Authentication → Sign-in method → **Anonymous** must be enabled. Then tap Retry. |
| **permission-denied**, or items will not save and show a timeout | Publish the Firestore rules in section 3A (the Publish button must be pressed). |
| **Image upload takes too long** | Storage must be enabled and its rules published. The bucket name in the code must match the one shown in the Storage tab. |
| **"App library failed to load"** | An ad-blocker, VPN or network filter is blocking Google or CDN scripts. Disable it or switch networks, then Retry. |
| A change you uploaded does not show | Tap **Refresh**; if needed close and reopen the app. Check the GitHub Pages deploy has finished. |
| Opening `index.html` straight from a folder gives manifest / CORS errors | Always test using the GitHub Pages link, not the local file. |
