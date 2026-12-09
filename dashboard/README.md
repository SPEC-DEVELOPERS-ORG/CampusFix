# CampusFix Dashboard

The admin app. Admins see every report, assign work to technicians and change ticket status.

> CampusFix is an independent student project. It is not an official service of Jimma University.

## What this folder does
- Ticket table with filters, and loading, empty and error states
- Summary counts (open, late, done)
- Assignment and status controls
- Admin sign-in

## Uses the shared backend
This app calls the one shared backend in `../backend`. It has its own settings and its own deployment, separate from the frontend.

## Technology
Plain HTML, CSS and JavaScript (ES modules) with Bootstrap. No build step.

## Planned structure
```
dashboard/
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
Then open `http://localhost:5500`. Do not open the file by double-clicking, because ES modules need a server.

## Rules
- Until the backend is ready, `js/api.js` returns sample data in the exact shape of the API contract. Then only that file changes.
- Escape all text from users before showing it. This is a release blocker.
- Keep tokens out of the address bar.
- Never put a secret key in this folder.

## People
Lead: Abdisa Ararso. UI: Elias.

## Working here
Branch from `staging`, open a pull request into `staging`, add a clear description and screenshots, and wait for a review.
