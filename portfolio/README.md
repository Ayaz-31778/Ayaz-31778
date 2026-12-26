# AYAZ — Personal Portfolio

Premium, responsive personal portfolio for **Shaik Ayaz Dadavali**. Built with React 19, Vite, React Router and Lucide icons.

## Features
- Responsive dark / olive portfolio with About, Skills, Projects, Experience, Education, Achievements, Events and Contact sections.
- `/admin` content studio with editable profile/about content and add/edit/delete controls for skills, projects, experience, education, achievements and events.
- Local browser persistence for development preview.
- Optional Supabase persistence and email/password sign-in foundation.
- Vercel SPA rewrite configuration.

## Run locally
```bash
npm install
npm run dev
```

## Supabase setup
1. Create a Supabase project.
2. Copy `.env.example` to `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. Run `supabase/schema.sql` in the Supabase SQL editor.
4. Create your admin identity in Supabase Auth and disable public sign-ups.
5. Complete and test the policies in `supabase/SECURITY.md` before enabling production writes.

Never place a Supabase service-role key in frontend code. Admin routes must be protected by server/database authorization.

## Deploy to Vercel
1. Push this repository to GitHub.
2. Import it in Vercel.
3. Framework preset: Vite; Build command: `npm run build`; Output directory: `dist`.
4. Add Supabase environment variables after configuring Supabase.
5. Deploy.

## Personalize before launch
Review `src/data/portfolio.js`. Replace sample social destinations, validate project/status/achievement descriptions, and add approved screenshots and a current resume.