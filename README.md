# Dropship CRM

A commerce monorepo with a storefront and a separate admin application. Both use Next.js; npm workspaces and Turborepo coordinate the apps. The repository contains localization support and Supabase database migrations.

| Part | Role |
| --- | --- |
| Storefront | Customer-facing browsing flow on local port 3000. |
| Admin | Separate operations interface on local port 3001. |
| Database layer | Supabase schema migrations reviewed separately from the UI. |

## Work on a local copy

Review the workspace scripts in [package.json](package.json). Install dependencies locally and configure a disposable Supabase environment using synthetic data before testing features that access the database.

```bash
npm install
npm run dev
```

The root package also defines `build` and `lint`. Do not rely on the `setup` script: its implementation was not found in this checkout. This is a source walkthrough, not a verified live or production deployment. Never use customer data or production secrets for a demo.

For an interview, trace one seeded workflow through storefront, admin and database, then explain where authorization is enforced. Keep demo data separate from operational data.
