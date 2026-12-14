# Building Fund dashboard — setup

Two one-time steps: (A) point the dashboard at your Google Sheet, (B) publish it so residents can open it anytime. After that, your only typing is one row per cash event.

## A. Create the Google Sheet

1. Go to **sheets.new** and name it `Building Fund Ledger`.
2. Rename the first tab to `Ledger` (double-click the tab at the bottom).
3. Paste the header row and your first entries. The 6 columns, in this order:

   | Date | Type | Home | Amount | Description | Reference |
   |---|---|---|---|---|---|

   - **Date** — `YYYY-MM-DD` (or `DD/MM/YYYY`), e.g. `2026-12-01`.
   - **Type** — `Collected` or `Expense`.
   - **Home** — home number for `Collected`; leave blank for `Expense`.
   - **Amount** — plain number, no ₹ or commas.
   - **Description** — short note ("December dues", "Plastering 2nd floor").
   - **Reference** — paste a photo link if you have one (optional). Tip: click the photo in the sheet → *Share → copy link*, then put it here.
4. `ledger-template.csv` in this folder has a ready-made example you can paste.
5. **Share it:** top-right *Share* → change to **Anyone with the link → Viewer**.
6. Copy the **Sheet ID** from the URL:
   `https://docs.google.com/spreadsheets/d/`**`THIS_PART_IS_THE_ID`**`/edit`

## B. Point the dashboard at your sheet

1. Open `index.html` in any code editor (VS Code, Notepad, etc.).
2. Near the top, find this line:
   ```js
   SHEET_ID: "PASTE_GOOGLE_SHEET_ID_HERE",
   ```
   Replace the placeholder with your ID:
   ```js
   SHEET_ID: "1AbCdefGhIjKl...your-actual-id",
   ```
3. Also edit the other values on that same `CONFIG` block if they differ from your building:
   - `HOMES: 8`
   - `MONTHLY_DUE: 1000`
   - `BUILDING_NAME: "Building Fund"`
4. Save the file. Open it in a browser — your live dashboard should appear.

## C. Publish to GitHub Pages (so residents get a link)

One-time:

1. Go to **github.com/new** and create an empty public repository (no README), e.g. `building-funds`.
2. On your computer, inside this `Building Funds` folder:
   ```
   git add .
   git commit -m "building fund dashboard"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/building-funds.git
   git push -u origin main
   ```
   *(Enter your GitHub username/password when asked.)*
3. In the repo on github.com: **Settings → Pages → Build and deployment → Source: "Deploy from a branch" → select `main` / `(root)` → Save**.
4. In a minute or two, a URL like `https://YOUR-USERNAME.github.io/building-funds/` goes live. That's the link you send to all 8 residents — view-only, no account needed.

Keep your Google Sheet as the single source of truth; edit entries there and the dashboard updates the next time anyone opens the link.

## Day-to-day (all you do from now on)

- Cash comes in from Home 3 → add one row: `2026-12-05, Collected, 3, 1000, December dues`.
- You spend money → add one row: `2026-12-10, Expense, , 3450, Painting 3rd floor, <photo link>`.
- **Month ends? Do nothing.** The dashboard works out "this month" from the dates automatically — it flips to the new month on the 1st by itself.

## Rules that keep it transparent

- Only you (the treasurer) can edit the sheet. Residents get the Pages link (read-only) or the raw-sheet link at the bottom of the dashboard.
- Every expense row gets a photo link — that's the whole "no second thoughts" part.
- Post the dashboard link in the residents' group chat so it's one tap away.
