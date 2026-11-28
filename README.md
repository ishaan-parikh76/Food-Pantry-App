# Pantry Supply Hub: Firebase version

Files: `index.html` (the app), `firebase-config.js` (your project keys), `firestore.rules` (who can read/write what), `firebase.json` (deploy settings).
It must be served over http(s). Opening index.html directly from disk won't work (browsers block the module import).

## One-time setup (about 20 minutes)
1. Go to console.firebase.google.com and create a project (Google Analytics not needed).
2. **Build > Firestore Database > Create database** (production mode, pick a US region).
3. **Build > Authentication > Get started > Email/Password > Enable.**
4. **Project settings > Your apps > Web (</>)**: register an app and copy its config into `firebase-config.js`.
5. Deploy the rules and the site. Install Node.js, then in this folder run:
   `npm i -g firebase-tools`, `firebase login`, `firebase init` (choose Firestore and Hosting, keep existing files), `firebase deploy`.
   (Rules can also be pasted into Firestore > Rules in the console. Any static host works for the site: Netlify, Cloudflare Pages, GitHub Pages.)
6. In **Authentication > Users**, add yourself (email and password).
7. In **Firestore**, create collection `users`, with a document whose ID is your user's **UID** (copy it from the Users tab), and a field `role` = `staff`.
8. Open the site, sign in, and click **Load sample data** (or enter your real inventory).
9. For each partner pantry: add an Auth user, then a `users/<their UID>` doc with `role` = `pantry` and `pantryId` = the ID of their document in the `pantries` collection.

## Roles
- **Public (no login):** the donor page. Can read items and settings.
- **pantry:** can read items and pantries, submit requests, and see only their own pantry's requests.
- **staff:** can do everything.

## Know before going live
- The public can read the items collection, so exact counts are technically visible to anyone who looks. Fine for most food banks; tell me if you'd rather publish a needs-only copy.
- The interface doesn't hide staff tabs from pantries; the rules just block their changes (they'll see an error message).
- Back up regularly (Firestore > Import/Export, or ask for a CSV export button). Free tier limits are generous for this scale, but check current Firebase pricing.
