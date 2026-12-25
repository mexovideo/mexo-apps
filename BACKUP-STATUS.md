# MEXO VIDEO — Backup & Status (2026-12-25)

Verified in Firebase Console (project: mexo-video, Spark no-cost plan):

- Hosting: LIVE at https://mexo-video.web.app — current release 2026-12-25 10:50 AM, version 4d38f8 (rollback available in console release history).
- Firestore: LIVE, (default) database, asia-south1, Standard edition. Collections include nvUsers, nvVideos, nvPhotoPosts, users, videos, photos and others. No data was changed.
- Firestore Rules: published, 3263 lines, latest console version 2026-12-25 10:33 AM; version history in console is the rules backup/rollback point. Ends with default deny (allow read, write: if false). No open 'allow write: if true' found.
- Authentication: Email/Password and Google providers enabled; Firebase Auth users list was empty at check time (app login is mobile-number based).
- Cloud Storage: NOT enabled. Console says upgrading the project is required. Not enabled (paid).
- This public repo does NOT contain the full app source code or the full Firestore rules text. Do not put secrets, user data or gateway credentials here. Full source + rules backup should go to a PRIVATE repository via Firebase CLI / local source folder.
- Known intentional public reads in rules: id_directory (pre-login mobile-to-login-email lookup), download counter, approvedApps. Review id_directory privacy before any rules change; changing it can break login.
