# Colt 45's coaches' app

A web app for the Colt 45's 10U coaches: field positions by inning, pitch counts, roster, schedule, lineups and playing time.

- The site is served by GitHub Pages from the `main` branch.
- Team data is stored in Google Firebase (Firestore). Coaches sign in with the shared team login.
- `firebase-config.js` holds the Firebase project settings. They are not secret; the login and Firestore rules protect the data.
- `firestore.rules` holds the security rules to paste into the Firebase console.
