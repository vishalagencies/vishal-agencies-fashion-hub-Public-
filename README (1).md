# VISHAL AGENCIES TRUSTED FASHION HUB
Responsive public catalogue with an admin login and photo/category management.

Supabase project URL and publishable key are configured in `index.html`.
Expected Supabase setup: public bucket `fashion-catalogue`; tables `categories` and `products`; RLS policies from the setup steps; admin user `rt167099@gmail.com`.

Deploy to Vercel by importing this repository. Use Framework Preset `Other`, Build Command blank, Output Directory `.`.

Never add a Supabase secret/service_role key or database password to this repository. The publishable key is intended for browser use only when RLS is correctly configured. Test read-only customer access and admin upload/delete before sharing the site publicly.
