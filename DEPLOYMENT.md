# Deployment Guide — FindBack Cambodia

## Local Development
```bash
npm install
npm run dev
```

## Run Tests & Production Build Check
```bash
npx vitest run
npm run build
```

## Deploy to Vercel / Cloudflare Pages / Netlify
1. Connect the `findback-cambodia` folder as the project root.
2. Build command: `npm run build`
3. Output directory: `dist`
4. Environment variables:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_APP_URL` (your production HTTPS domain)
5. Add SPA fallback rewrite so all 19 client routes resolve to `index.html` (`vercel.json` or `_redirects` included below).
