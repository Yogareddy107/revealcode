# Deploying to Netlify

Follow these steps to deploy this Vite + React project to Netlify (manual or via Git):

1. Build settings
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`

2. Environment variables (Site → Settings → Build & deploy → Environment)
   - `VITE_SUPABASE_URL` — your Supabase project URL
   - `VITE_SUPABASE_PUBLISHABLE_KEY` — your Supabase anon/public key
   - Add any other keys your app needs (e.g., third-party APIs)

3. SPA routing
   - This repository includes `netlify.toml` and `public/_redirects` so all routes are served from `index.html` (single-page app fallback).

4. Deployment methods
   - Connect your Git repository in Netlify for automatic deploys on push.
   - Or build locally and deploy the `dist` folder manually (Netlify UI or CLI):

```sh
npm run build
npx netlify deploy --prod --dir=dist
```

5. Notes
   - The project uses Vite which outputs the production build to `dist` by default.
   - Make sure required environment variables are present in Netlify or the build will fail or the app will lack runtime configuration.

If you want, I can also add a CI/env-check script that errors early when required env vars are missing from the build environment.