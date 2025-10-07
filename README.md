# Content Designer Assistant — Prototype

This is a runnable Vite + React prototype for the Content Designer Assistant (high-fidelity).
Included files:
- package.json
- index.html
- src/main.jsx
- src/App.jsx
- src/styles.css

How to run locally:
1. Install dependencies:
   ```bash
   npm install
   ```
2. Run dev server:
   ```bash
   npm run dev
   ```
3. Open the printed local URL (usually http://localhost:5173) to view the prototype.

Deploy:
- Drag & drop this project to Vercel or Netlify for a one-click deploy.

Notes:
- This is a front-end prototype only (no backend / persistence).
- To enable real integrations (Slack, Figma, calendar), you'll need to add auth and backend services.


## One-click deploy options

### Vercel (recommended)
1. Create a new project in Vercel and connect your GitHub repo (or drag-and-drop the project folder).
2. If using GitHub, add the following repo secrets: `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`.
3. Push to `main` branch to trigger the GitHub Action deploy.

### Netlify
1. Create a new site from Git in Netlify, connect your GitHub repo, and set build command `npm run build` and publish directory `dist`.
2. Or drag-and-drop the `dist` folder after building locally.
3. For GitHub Actions deploy, add `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` to repo secrets.

