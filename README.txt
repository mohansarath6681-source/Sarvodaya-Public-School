# Sarvodaya Public School App — Prototype v1

## Run
Open `index.html` in a browser, or upload all files to a static host such as GitHub Pages.

## Included
- Responsive dashboard for mobile and desktop
- Student and teacher record entry
- Attendance register
- Fee register
- Homework, exam result and notices
- PWA manifest and service worker
- School icon

## Important limitations
This is a front-end prototype. Records are stored in the browser on the device using localStorage. They do NOT sync between devices, and there is no secure authentication or cloud database yet. Role selection is a demo only. Do not enter real student data or sensitive information.

## Next production step
Connect Firebase (Authentication + Firestore) or another secured backend, configure role-based access rules, backups, parent accounts and deployment. This requires the school's approved Firebase project/configuration and an authorized administrator.
