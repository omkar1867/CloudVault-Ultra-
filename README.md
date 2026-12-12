# Nimbus – Cloud File Manager

Nimbus is a personal cloud file manager. Sign in, drop files in, and they are sorted into **Documents, Images, Videos and Others** inside your own Firebase Storage. No build step: plain HTML, CSS and JavaScript.

## Features
- Email/password and Google sign-in (Firebase Authentication)
- Drag-and-drop or multi-file upload with live progress (up to 100 MB each)
- Automatic sorting by file type, with counts per category
- Search, image thumbnails, open, copy share link, delete
- Private by default: storage rules limit every user to their own folder
- Light and dark theme, responsive down to phones

## Project structure
```
nimbus/
├── index.html            app shell
├── css/style.css         styles
├── js/app.js             auth, upload, list, delete
├── js/firebase-config.js your Firebase keys (edit this)
├── assets/logo.svg       logo and favicon
├── storage.rules         Firebase Storage security rules
├── firebase.json         lets the Firebase CLI deploy the rules
├── netlify.toml          Netlify settings
└── docs/                 FIREBASE_SETUP.md, NETLIFY_DEPLOY.md
```

## Quick start
1. Follow [docs/FIREBASE_SETUP.md](docs/FIREBASE_SETUP.md) and paste your config into `js/firebase-config.js`.
2. Run it locally (ES modules need a server, not `file://`):
   ```bash
   python3 -m http.server 8000   # or: npx serve .
   ```
   Open http://localhost:8000.
3. Deploy with [docs/NETLIFY_DEPLOY.md](docs/NETLIFY_DEPLOY.md).

## How files are stored
`users/<uid>/<category>/<timestamp>_<filename>` in your Storage bucket. The category tabs are built by listing those folders, so no database is needed. For thousands of files per user, add Firestore for metadata.

## Security notes
- The Firebase web config is public by design. Your protection is `storage.rules`, so publish it before sharing the site.
- "Copy link" creates a long, unguessable download URL. Anyone with it can open that file.

## Licence
MIT. Use it, change it, put it in your portfolio.
