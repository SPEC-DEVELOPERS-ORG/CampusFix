# CampusFix Backend

The single shared backend for CampusFix. Both the dashboard and the frontend connect to it. Do not create another backend.

> CampusFix is an independent student project. It is not an official service of Jimma University.

## What this folder does
- Database (Postgres on Supabase) and sign-in (email link for @ju.edu.et addresses)
- Rules for who can do what (reporter, technician, admin)
- The API at `/api/v1`
- Validation and the ticket workflow (statuses, deadlines)

## Technology
Node.js and Express, with Supabase behind it.

## Planned structure
```
backend/
├── src/          app, routes, middleware, validation
├── db/           numbered SQL files
├── docs/         system_design_architecture.md, test-cases.md
├── .env.example  names of settings, no real values
└── package.json
```

## Run it
```
npm install
cp .env.example .env     # then fill in your own values
npm start
```
Check that `/health` answers.

## API rules
- Address starts with `/api/v1`. Send the sign-in token as `Authorization: Bearer <token>`.
- Success: `{ "data": ... }`. Failure: `{ "error": { "code": "...", "message": "..." } }`.
- The full contract is in `docs/system_design_architecture.md`, section 8.

## Security rules
- Never commit `.env`. Only commit `.env.example`.
- The Supabase secret key stays on the server. It never goes in the dashboard or frontend.

## People
Lead: Soreti Daba. Support: Abdisa Ararso.

## Working here
Branch from `staging`, open a pull request into `staging`, add a clear description and screenshots, and wait for a review.
