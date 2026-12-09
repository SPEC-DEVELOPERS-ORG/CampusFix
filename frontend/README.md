# CampusFix Frontend

The app for reporters and technicians. Role-based access control (RBAC) decides what each person can see and do.

> CampusFix is an independent student project. It is not an official service of Jimma University.

## What this folder does
- Email-link sign-in (no password, no role choice)
- Report form for a campus problem
- Reporters follow their tickets and confirm or reopen a fix
- Technicians see the jobs assigned to them and update their status

## Uses the shared backend
This app calls the one shared backend in `../backend`. It does not have its own backend.

## Technology
Plain HTML, CSS and JavaScript (ES modules) with Bootstrap. No build step.

## Planned structure
```
frontend/
├── index.html
├── css/
├── js/
│   ├── config.js          API address for this app, no secrets
│   ├── config.example.js  example to copy
│   └── api.js             talks to the backend; sample data until it is ready
└── README.md
```

## Run it
Serve the folder with a local server, for example:
```
python -m http.server 5500
```
Then open `http://localhost:5500`. Do not open the file by double-clicking.

## Rules
- Until the backend is ready, `js/api.js` returns sample data in the exact shape of the API contract. Then only that file changes.
- Screens must work at 360 px width.
- No university logo and no office contacts. Show the student-project notice.
- Escape all text from users before showing it. This is a release blocker.
- Never put a secret key in this folder.

## People
Lead: Biniyam. UI: Emmanuel.

## Working here
Branch from `staging`, open a pull request into `staging`, add a clear description and screenshots, and wait for a review.
