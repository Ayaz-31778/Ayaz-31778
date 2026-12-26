# AYAZ portfolio — setup guide

The full application source is in the downloadable `ayaz-portfolio-starter.zip` shared in the ChatGPT conversation. Extract the `ayaz-portfolio` folder, then copy its contents into this `portfolio/` directory in the repository, preserving the `src/` and `supabase/` folders.

## Local run
```bash
cd portfolio
npm install
npm run dev
```

## Deployment
Import this repository into Vercel and set the project Root Directory to `portfolio`. Use Vite, build command `npm run build`, output directory `dist`.

## CMS security
The starter has local-browser draft persistence for preview and optional Supabase wiring. Before using an internet-facing admin dashboard, configure Supabase Auth, turn off public signups, and implement/test admin-only database write policies as documented in `supabase/SECURITY.md`. Do not expose a service-role key in client-side code.

Review `src/data/portfolio.js` for contact details, social URLs and project links before publishing.