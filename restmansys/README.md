# Restaurant Staff Management System

A lightweight staff hub and management terminal for a restaurant, built as a single-page app backed by Firebase Realtime Database. It covers three levels of access — staff, manager, and owner — from one `index.html` file.

**Live demo:** _add your Firebase Hosting URL here once deployed_

## Features

**Staff Portal**
- Self-service account registration and login
- Personal dashboard: assigned role, estimated weekly payroll, weekly schedule
- Time clock (Time In / Time Out) with daily timestamp and shift-hours tracking

**Management Console — Manager Terminal**
- Full staff roster with editable role and hourly pay rate per employee
- Weekly shift-grid schedule editor per employee (per-day start/end time or marked as a rest day)
- Live "today's attendance" log showing who's clocked in/out and total hours
- Remove employee accounts

**Management Console — Owner Superadmin Hub**
- Read-only system-wide staff roster (ID, name, role, email)
- Create and revoke manager accounts
- Accessed via a master admin key, separate from individual manager logins

## Tech Stack

- HTML, CSS, vanilla JavaScript — no build step, no framework
- [Firebase Realtime Database](https://firebase.google.com/docs/database) for data storage
- [Firebase Hosting](https://firebase.google.com/docs/hosting) (recommended) for deployment

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Connect your own Firebase project
This app talks to Firebase directly from the browser, so it needs a `firebaseConfig` pointing at your own project.

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Realtime Database**
3. In `index.html`, replace the `firebaseConfig` object with the values from your project settings (Project settings → General → Your apps → SDK setup and configuration)

### 3. Run it locally
No build tools required — just open `index.html` in a browser, or serve it locally:
```bash
npx serve .
```

## Deployment

This project deploys cleanly to **Firebase Hosting** since it already shares a project with the Realtime Database:

```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # select your existing Firebase project, public dir = folder containing index.html
firebase deploy --only hosting
```

Your site will be live at `https://<your-project-id>.web.app`.

Any static host works too (GitHub Pages, Netlify, Vercel) — this is a single self-contained HTML file with no server-side code.

## ⚠️ Known Limitations / Before Going Public

This project prioritizes functionality over production-grade security. Before deploying somewhere staff will actually use it with real data:

- **Passwords are stored in plain text** in the Realtime Database (both staff and manager accounts). Consider migrating to [Firebase Authentication](https://firebase.google.com/docs/auth) instead of hand-rolled credential checks.
- **The owner login uses a shared master key** (defaults to `owner123` in the database on first run). Change this immediately, and treat it as a password, not a public constant.
- **Realtime Database rules matter more than the API key.** The `firebaseConfig` in `index.html` is visible to anyone who views the page source — that's normal for Firebase client apps, but it means your [Database Rules](https://firebase.google.com/docs/database/security) are what actually control who can read or write staff/manager data. Lock these down before sharing a live link.

## Project Structure

```
.
└── index.html   # entire app: markup, styles, and Firebase logic in one file
```

## Credits

A project by Cedric Forcadilla, King Jasper Yadao, and John Michael Nudalo.

## License

_No license specified yet — add one (e.g. MIT) if you want others to be able to reuse this code._
