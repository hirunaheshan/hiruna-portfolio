# Hiruna Portfolio
1. Create a free project at supabase.com. SQL Editor: run supabase/setup.sql.
2. Authentication > Users > Add user (your admin email + password). Then Auth > Providers > Email: disable "Allow new signups".
3. Copy .env.example to .env.local and fill URL + anon key (Project Settings > API). The anon key is public by design; RLS blocks all writes unless signed in.
4. npm install && npm run dev. Admin at /admin.
5. Deploy free on Vercel (add the same two env vars).
Edit contact details and skills in lib/config.ts.
