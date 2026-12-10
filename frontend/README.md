# Smart AI Attendance System — Frontend

Contains both recovered frontend builds:
1. **Standalone Campus SaaS (`index.html`)** — Zero-build HTML5 + Tailwind CSS + Chart.js + QRCode.js + Lucide application with Student, Faculty, and Admin portals, VFSTR Section 29 dataset (75 students, 8 subjects), offline sync, and Gemini AI advisor.
2. **Modular React + TypeScript + Vite App (`react-app/`)** — Full TypeScript SPA (`src/App.tsx`, `src/lib/haversine.ts`, `src/lib/attendanceMath.ts`, `src/lib/offlineSync.ts`, `src/lib/aiInsights.ts`, `src/lib/supabase.ts`).

## Cross-Origin Backend Connection
By default, `index.html` calls `/.netlify/functions/gemini` on the same origin. If hosted on GitHub Pages while the backend is on Netlify, set your backend URL in browser console or configuration:
```js
localStorage.setItem('smart_ai_backend_url', 'https://your-backend.netlify.app');
```
