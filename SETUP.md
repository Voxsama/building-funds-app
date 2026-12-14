# Building Fund — Gmail-gated web app: setup

**How it works:** residents open one link and sign in with the Gmail you registered for them. The ledger lives in the cloud (Firebase, free tier) — **nothing is stored on any phone**, so a phone format loses nothing. When someone moves out, you delete their Gmail in the admin panel → their access ends the next time they open the app.

Roles:
- **admin** (you + committee): records entries, manages residents, sees the inbox of "I paid" pings and disputes, exports CSV.
- **resident**: views the live dashboard, confirms their own payments, disputes, or pings "I paid, not recorded."

## One-time setup (~15 min)

### 1. Create the Firebase project
1. Go to **console.firebase.google.com** → **Add project** → any name (e.g. `building-fund`).
2. In the left menu: **Build → Authentication → Get started** → **Sign-in method** tab → turn on **Google**. (Add your Gmail there as a "Test user" so you can test.)
3. **Build → Firestore Database → Create database** → **Start in production mode** → pick location (e.g. `asia-south1`).
4. **Build → Firestore → Rules** → paste the entire contents of `RULES.txt` in this folder → **Publish**.

### 2. Put your Firebase config into the app
1. **Project settings (gear icon) → General → Your apps → Web** → register a web app (any name).
2. It shows a `firebaseConfig` object with `apiKey`, `authDomain`, `projectId`, `appId`.
3. Open `index.html` in a code editor, find `PASTE_FIREBASE_CONFIG` and replace the whole object:
   ```js
   const firebaseConfig = {
     apiKey: "AIza...", authDomain: "building-fund-xxxxx.firebaseapp.com",
     projectId: "building-fund-xxxxx", appId: "1:123:web:abc"
   };
   ```

### 3. Create the fund settings
In **Build → Firestore → Data** → **Start collection** →
- Collection ID: `funds`
- Document ID: `meta`
- Add fields: `buildingName` (string, e.g. "Building Fund"), `homes` (number, 8), `monthlyDue` (number, 1000)

### 4. Register yourself as the first admin
Still in Firestore → **Start collection**:
- Collection ID: `residents`
- Document ID: **your full gmail address, lowercase** (e.g. `you@gmail.com`)
- Fields: `name` (string, "Admin"), `role` (string, `admin`), `home` (number, e.g. 1 — or skip it)

### 5. Publish the app
1. Create an empty public repo on **github.com/new**, e.g. `building-funds-app`.
2. From this folder in your terminal:
   ```
   git add .
   git commit -m "building fund app"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/building-funds-app.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Deploy from branch → `main` / `(root)` → Save**.
4. Your live link: `https://YOUR_USERNAME.github.io/building-funds-app/`

### 6. Register the residents
Open the app, sign in as your admin Gmail → **Residents** tab → add each resident: their Gmail, name, home number. Add any committee member with role **admin**.

## Day-to-day
- **Cash in** → Admin: *Record entry* → Collected, home #, 1000, "December dues".
- **Spent** → Admin: *Record entry* → Expense, amount, description, paste the receipt photo link.
- **Resident pings "I paid"** → you'll see it under **Inbox**; tap *Record it* (the form prefills).
- **Resident disputes** → **Inbox** shows what; fix the entry or tap *Remove flag*.
- **Month end** → do nothing; the dashboard flips months automatically from the dates.
- **Someone moves out** → **Residents** tab → *Remove* their Gmail. Done.

## Notes
- Everyone's data is viewable only by registered GMAILs; the Firestore rules (`RULES.txt`) enforce this server-side — a resident can't read what they shouldn't, and can only touch their own confirm/dispute flags.
- The app signs out and keeps no persistent data on the phone (session-only auth), so "delete from their device" is satisfied: there's nothing on the device.
- Firestore + Auth free tier is huge for 9 people and a few entries a month; you won't notice the bill (Spark plan = $0 up to generous limits).
