# AYAZ — Personal Portfolio

Premium responsive personal portfolio for Shaik Ayaz Dadavali, built with React 19 and Vite.

## Included
- Public portfolio: About, Skills, Projects, Experience, Education, Achievements, Events and Contact.
- Content Studio for editing profile/about and adding, editing or deleting portfolio entries.
- Browser-local persistence for quick content updates.
- Vercel SPA rewrite configuration.

## Run locally
```bash
npm install
npm run dev
```

## Content Studio limitation
The current Content Studio saves edits in the current browser's localStorage. This is a working local editing experience, **not a shared production CMS**. Visitors on other devices will not see your edits. Before public launch, connect a backend such as Supabase, implement administrator-only authentication and row-level security, and test all access policies. Never put service-role keys in frontend environment variables.

## Deploy to Vercel
Import this repository and set **Root Directory** to `portfolio`. Framework: Vite. Build command: `npm run build`. Output directory: `dist`.

Review contact links and personal details in `src/data.js` before publishing.
