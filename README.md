# Neon Control Centre — Tester-2

This repository contains the static dashboard UI for Mayuu's Neon Control Centre. It authenticates through Neon Auth and sends all privileged Neon Management API and SQL operations to a server-side Vercel API.

## Architecture

- Frontend: GitHub Pages at `https://mayuu-p.github.io/Tester-2/`
- Authentication: Neon Auth (Mayur-System project)
- Backend: `mayuu-control-neon-api` Vercel project, route `/api/control-centre`
- Management: Neon API v2, called only from the server
- SQL: connection URI retrieved server-side for an allowlisted project and branch; database queries never expose connection strings to the browser.

## Required backend secrets

In Vercel, open the [Mayuu Control API environment settings](https://vercel.com/mayurpisal627-devs-projects/mayuu-control-neon-api/settings/environment-variables) and add:

- Preferred: `NEON_API_KEY_PHANTOM`, `NEON_API_KEY_QR`, `NEON_API_KEY_MAYUR` — three encrypted project-scoped Neon API keys, one per project.
- Simpler alternative: `NEON_API_KEY` — one personal API key with access to all projects your account can reach. This is broader access; use only if you accept that scope.
- Never paste any key into GitHub, this HTML page, chat, or browser storage.
- `NEON_ORG_ID` — already configured as `org-rough-rain-01039784`.
- `CONTROLLED_PROJECT_IDS` — already configured to allow only the QR System, PHANTOM Control Centre and the unused Mayur project.
- `NEON_AUTH_JWKS_URL` — already configured.
- `DATABASE_URL` — already configured for the server-side owner identity lookup.

Project-scoped keys are preferred because each key is limited to one project. The backend still enforces an explicit project allowlist and owner email allowlist.

## Deploy

The API route lives in the `Mayuu_Control` repository and is deployed as part of the `mayuu-control-neon-api` Vercel project. The dashboard UI is served by GitHub Pages from `main` / root.

## Safety

- No Neon API key or Postgres connection URI is shipped to the browser.
- Project IDs are checked against the server-side allowlist.
- SQL is limited to one statement and 20,000 characters.
- Writes and DDL require explicit confirmation.
- High-risk server and role operations are blocked.
- Use read-only queries first; SQL write access can still permanently change production data.
