# KYRO Group website setup

## Files
- `index.html`: public company website
- `style.css`, `script.js`: design and navigation
- `account.html`, `account.css`, `auth.js`: account creation, login and password recovery
- `supabase-config.js`: public Supabase project configuration

## Supabase authentication
1. Create a project at https://supabase.com/dashboard.
2. In Project Settings → API, copy the Project URL and publishable key (or legacy anon public key).
3. Add both to `supabase-config.js`. Only the public key belongs in browser code. NEVER expose the `service_role` key.
4. In Authentication → Providers, enable Email/password sign-in and email confirmation.
5. In Authentication → URL Configuration, set the Site URL to your deployed GitHub Pages URL and add that URL plus `/account.html` to Redirect URLs.

## Resend automated authentication emails
Resend can deliver Supabase's confirmation and password-reset emails through custom SMTP.
1. Create a Resend account at https://resend.com and verify a domain you control.
2. Create an SMTP credential in Resend. Keep it secret.
3. In Supabase → Authentication → SMTP Settings, enable custom SMTP and enter the Resend SMTP settings shown in the current Resend dashboard/docs.
4. Use a sender address on your verified domain, such as `accounts@yourdomain.com`. Your public contact address remains `kyromusic.official@gmail.com`.
5. Edit Supabase Authentication → Email Templates and test confirmation and password recovery.

Do not place Resend API keys or SMTP credentials in GitHub files. GitHub Pages is static hosting; any future custom server-side email workflows should run in a secure backend such as a Supabase Edge Function.

## GitHub Pages
Upload all files to the repository root, then Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
