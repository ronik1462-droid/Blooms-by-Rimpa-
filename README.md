# Blooms by Rimpa

A React + Vite storefront with a Supabase-backed catalogue and admin sign-in. Customers order directly through WhatsApp; no online payment is collected.

## Deploy on Netlify
- Build command: `npm run build`
- Publish directory: `dist`
- Add environment variables:
  - `VITE_SUPABASE_URL`: Supabase project URL
  - `VITE_SUPABASE_ANON_KEY`: Supabase publishable key

Copy `.env.example` to `.env` for local development, then run `npm install` and `npm run dev`.

Admin access uses the store's Supabase Auth account. WhatsApp orders: +91 90832 26408.