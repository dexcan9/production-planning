# Production Planning

The Student Works Painting production board, as a static site on GitHub Pages.
Sign-in and data are in Firebase (free Spark plan). This repository holds only the
site's code: no client data.

## One-time setup

1. **Create the Firebase project.** At https://console.firebase.google.com, add a project
   (Google Analytics can be off).
2. **Turn on sign-in.** Go to Build > Authentication > Get started, then Sign-in method >
   Email/Password > Enable.
3. **Create the database.** Go to Build > Firestore Database > Create database, pick a
   location near you (northamerica-northeast1 is Montreal), and start in production mode.
4. **Paste the rules.** In Firestore Database > Rules, paste in the contents of
   `firestore.rules`. Replace `OWNER_EMAIL` with your own sign-in email in lower case,
   then Publish.
5. **Register the web app.** In Project settings > General > Your apps, add a Web app
   (</>). Copy the `apiKey`, `authDomain`, `projectId` and `appId` values into
   `firebase-config.js` in this repository. They are not secrets.
6. **Allow the site's address.** In Authentication > Settings > Authorized domains, add
   `<your-github-username>.github.io`.
7. **Turn on GitHub Pages.** In this repository, go to Settings > Pages > Deploy from a
   branch > `main` / root.

## First use

1. Open the site, press **Create an account** with your owner email, and confirm the
   email you get.
2. In the old board on claude.ai, use **Data > Download a backup**. On the new site,
   use **Data > Import a backup** to bring everything over.
3. Use **Team** to add your Production Manager's email as an Editor. Send them the link:
   they create an account with that same email.

Anyone else who makes an account sees nothing.
