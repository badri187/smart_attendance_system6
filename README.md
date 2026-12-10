# Smart AI Attendance System

AI-Powered, Location-Verified, and Intelligent Attendance Management System for **VFSTR (Vignan University) · Section 29**.

## Folder Structure
```
smart-ai-attendance-system/
├── frontend/                   # Standalone Campus SaaS (index.html) + React/TS app (react-app/)
├── backend/
│   ├── netlify/functions/      # CORS-enabled Gemini AI serverless proxy (gemini.js)
│   └── supabase/               # PostgreSQL RLS schema (schema.sql) & Edge Functions
├── docs/                       # Deployment guide & code audit testing report
├── .github/workflows/          # GitHub Pages workflow publishing ./frontend
├── netlify.toml                # Monorepo Netlify config (publish=frontend, functions=backend/netlify/functions)
├── .env.example                # Environment variable template
└── .gitignore
```

## Quick Deployment
1. **GitHub Pages (Frontend):** Push this repo to `main` and enable **Settings → Pages → Source: GitHub Actions**.
2. **Netlify (Frontend + Gemini Proxy):** Connect this repo on Netlify; `netlify.toml` automatically publishes `frontend/` and deploys `backend/netlify/functions/gemini.js`. Add `GEMINI_API_KEY` in Netlify Environment Variables.
3. **Supabase (Database & Edge Functions):** Run `backend/supabase/schema.sql` in the Supabase SQL Editor, then deploy `setup-first-admin` and `verify-qr-attendance` via `supabase functions deploy`.
