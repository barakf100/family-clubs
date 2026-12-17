# Setup: family memberships site on GitHub Pages

The site is three files: `index.html`, `firebase-config.js` and `firestore.rules`.
GitHub Pages hosts the page. Firebase (free Spark plan) handles Google sign-in and stores the cards.
Takes about 15 minutes.

## 1. Create the Firebase project

1. Go to https://console.firebase.google.com and click **Create a project**. Any name, e.g. `family-clubs`. Google Analytics: off.
2. **Build > Authentication > Get started > Sign-in method > Google > Enable**. Pick a support email, Save.
3. **Build > Firestore Database > Create database**. Location: `eur3 (europe-west)` or the closest to you. Start in **production mode**.

## 2. Lock it to the family

1. Open `firestore.rules`, replace the two sample emails with the family's Google addresses (lowercase), one per line, each in quotes and separated by commas.
2. In Firebase: **Firestore Database > Rules**, replace everything with the contents of `firestore.rules`, click **Publish**.

To add someone later: add their email to the list and Publish again. Nothing else changes.

## 3. Connect the page to Firebase

1. **Project settings** (gear icon) > **Your apps** > the `</>` (Web) icon. Nickname: anything. Skip Firebase Hosting. Register.
2. Copy the values from the `firebaseConfig` it shows into `firebase-config.js`.
   These values are public by design; the rules from step 2 are what protect the data.

## 4. Put it on GitHub Pages

1. Create a repo under `barakf100`, e.g. `family-clubs`, and push the three files to `main`.
2. Repo **Settings > Pages > Build and deployment > Source: Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
3. After a minute the site is at `https://barakf100.github.io/family-clubs/`.

## 5. Allow the GitHub Pages address to sign in

Firebase: **Authentication > Settings > Authorized domains > Add domain** > `barakf100.github.io`.
Without this, the Google sign-in button fails with "unauthorized domain".

## Check it

- Open the site, sign in with a family account: you see the cards and can add one.
- Sign in with an account that is not in the list: you get "אין לחשבון הזה גישה" and no cards.

## Notes

- Free plan limits (50k reads and 20k writes a day) are far above what a family uses.
- Testing locally: the page must be served over http (e.g. `npx serve .`), not opened as a file,
  and `localhost` is already an authorized domain in Firebase.
