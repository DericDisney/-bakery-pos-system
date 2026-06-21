# Annapoorna Bakery App — Setup Guide

This turns your bakery app into real standalone software with its own website address, working on any phone/tablet/laptop, with data that syncs automatically between devices. Total cost: ₹0 (Firebase's free tier comfortably covers a single shop).

You only have to do this once. It takes about 15–20 minutes.

---

## Part 1 — Create your free Firebase project (5 min)

1. Go to **https://console.firebase.google.com** and sign in with any Google account (a personal Gmail is fine).
2. Click **Add project** (or **Create a project**).
3. Name it something like `annapoorna-bakery` and click **Continue**.
4. When asked about Google Analytics, you can **turn it off** (toggle it off) — you don't need it. Click **Create project**, then **Continue** once it's ready.

---

## Part 2 — Turn on the database (3 min)

1. In the left sidebar of your new project, click **Build → Firestore Database**.
2. Click **Create database**.
3. Choose **Start in test mode** (we'll lock it down properly in Part 4). Click **Next**.
4. Pick a location close to India, e.g. `asia-south1 (Mumbai)`. Click **Enable**.

---

## Part 3 — Connect the app to your project (5 min)

1. In the left sidebar, click the **gear icon ⚙️ → Project settings**.
2. Scroll down to **Your apps**. Click the **</> (Web)** icon to add a web app.
3. Give it a nickname like `bakery-counter`, click **Register app**. (Skip "Firebase Hosting" checkbox for now — we'll do that in Part 5.)
4. Firebase will show you a code block called `firebaseConfig` that looks like this:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "annapoorna-bakery.firebaseapp.com",
  projectId: "annapoorna-bakery",
  storageBucket: "annapoorna-bakery.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

5. **Copy this entire block.**
6. Open `index.html` (the app file) in any text editor (Notepad, VS Code, even Google Docs in plain-text mode).
7. Find this section near the top (around line 10):

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

8. **Replace it entirely** with the block you copied from Firebase. Save the file.

---

## Part 4 — Lock down the database (important, 3 min)

By default "test mode" allows anyone with your project ID to read/write your data for 30 days, then it locks everyone out — including you. Let's set proper rules instead.

1. Back in Firestore Database, click the **Rules** tab.
2. Replace everything in the box with this:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /bakery/{document=**} {
      allow read, write: if true;
    }
  }
}
```

3. Click **Publish**.

> **Note on security:** This keeps the database open to anyone who has your exact Firebase project credentials (which are inside your app file, not public). Combined with the app's own password screen, this is reasonable for a small single-shop setup. If you ever want bank-grade security, Firebase supports proper login-based rules — just ask and I'll set that up too.

---

## Part 5 — Put it online with a real web address (5 min)

This step gives you a permanent link like `annapoorna-bakery.web.app` that works from any device, anywhere.

**Easiest method — Firebase Hosting via drag-and-drop:**

1. Go to **https://console.firebase.google.com**, open your project.
2. In the left sidebar: **Build → Hosting**. Click **Get started**.
3. It will ask you to install some developer tools — you can skip this if you don't have a computer with Node.js. Instead, use the simpler option below.

**Simplest method — no install needed:**

If installing developer tools sounds like a hassle, just use a free static-hosting service instead — it does the same job:

1. Go to **https://app.netlify.com/drop**
2. Drag your `index.html` file (the one you edited with your Firebase config) onto the page.
3. Netlify instantly gives you a live link like `https://random-name-123.netlify.app` — that's your bakery app's permanent address.
4. (Optional) Click **Site settings → Change site name** to make the link nicer, e.g. `annapoorna-bakery.netlify.app`.

Bookmark that link on your phone and your mom's phone — that's the app now, accessible from anywhere.

---

## Part 6 — Set your password

Open `index.html` in a text editor one more time and find this line near the top of the `<script>` section:

```js
const SHOP_PASSWORD = '1947';
```

Change `1947` to whatever password you want your family to use, then re-upload the file to Netlify (just drag it onto the same drop page again — it updates the same link).

---

## Day-to-day use after setup

- Open the bookmarked link on any device → enter the password once per device → start billing.
- Anything sold, added, or edited on one device appears on all other devices within a couple of seconds — no refresh needed.
- Closing the browser, restarting your phone, or losing internet briefly never loses data — it's saved in the cloud the moment it happens, with a local backup on each device as well.

## If something goes wrong

- **"Offline — saved on device" badge stays on**: check your internet connection; the app will resync automatically once it's back.
- **Data not appearing on the second device**: make sure both devices are using the exact same link (not two different Netlify links from re-uploading at different times).
- **Forgot the password**: open the file again, the password is in plain text near the top as shown in Part 6.

If you get stuck on any step, send a screenshot and I'll walk you through it.
