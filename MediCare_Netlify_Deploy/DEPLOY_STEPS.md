# DEPLOY GUIDE — MediCare Pro on Netlify + Supabase Auth
# =========================================================
# Total time: ~15 minutes | 100% FREE

## YOUR 3-FILE PROJECT STRUCTURE
medicare-pro/
├── public/
│   └── index.html      ← your entire website (all 7 screens)
└── netlify.toml        ← tells Netlify: publish the /public folder


## STEP 1 — CREATE SUPABASE PROJECT (2 minutes)
# ─────────────────────────────────────────────
1. Go to https://supabase.com → click "Start your project" → sign in with GitHub
2. Click "New Project"
   - Name:     medicare-pro
   - Password: (save this!)
   - Region:   Southeast Asia (Singapore) ← closest to India
3. Wait ~60 seconds for project to spin up

4. Get your 2 keys (Settings → API):
   - Project URL    →  https://xxxxxxxxxxxx.supabase.co
   - anon/public    →  eyJhbGciO...  (long string)

5. Open public/index.html, find lines ~630-631:
   const SUPABASE_URL  = 'https://YOUR_PROJECT_ID.supabase.co';
   const SUPABASE_ANON = 'YOUR_ANON_PUBLIC_KEY';

   Replace both values with your real keys. Save file.


## STEP 2 — ENABLE GOOGLE LOGIN (5 minutes)
# ──────────────────────────────────────────
A. In Supabase → Authentication → Providers → Google → Enable it

B. Get Google OAuth credentials:
   1. Go to https://console.cloud.google.com
   2. Create new project (or use existing)
   3. APIs & Services → Credentials → + Create Credentials → OAuth 2.0 Client ID
   4. Application type: Web application
   5. Add Authorized redirect URI:
      https://YOUR_PROJECT_ID.supabase.co/auth/v1/callback
   6. Copy Client ID and Client Secret

C. Paste Client ID + Secret into Supabase → Google provider → Save

D. In Supabase → Authentication → URL Configuration:
   Site URL:       https://your-site-name.netlify.app
   Redirect URLs:  https://your-site-name.netlify.app/*


## STEP 3 — PUSH TO GITHUB (2 minutes)
# ──────────────────────────────────────
Since you already have GitHub:

Option A — GitHub Desktop (easiest):
   1. Open GitHub Desktop → File → New Repository
   2. Name: medicare-pro
   3. Local path: (choose this project folder)
   4. Click "Publish repository"

Option B — Command line:
   git init
   git add .
   git commit -m "MediCare Pro - initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/medicare-pro.git
   git push -u origin main

Option C — GitHub web (drag & drop):
   1. github.com → New repository → medicare-pro
   2. Drag your project folder files into the browser upload area


## STEP 4 — DEPLOY TO NETLIFY (3 minutes)
# ──────────────────────────────────────────
1. Go to https://netlify.com → Sign up with GitHub (free)
2. Click "Add new site" → "Import an existing project"
3. Choose GitHub → select your medicare-pro repo
4. Build settings (Netlify auto-detects netlify.toml):
   - Build command:   (leave blank)
   - Publish dir:     public
5. Click "Deploy site"

🎉 YOUR SITE IS LIVE at:  https://random-name-123456.netlify.app

6. (Optional) Rename: Site configuration → Change site name
   → Set to: medicare-pro  → https://medicare-pro.netlify.app


## STEP 5 — UPDATE SUPABASE URLS (1 minute)
# ──────────────────────────────────────────
In Supabase → Authentication → URL Configuration:
  Site URL:       https://medicare-pro.netlify.app    ← your actual URL
  Redirect URLs:  https://medicare-pro.netlify.app/*

This allows Google OAuth to redirect back to your live site.


## HOW IT ALL WORKS
# ──────────────────
Browser → Netlify CDN (serves index.html)
    ↓
User clicks "Continue with Google"
    ↓
Supabase → Google OAuth → redirects back to your site
    ↓
User is logged in → Dashboard shows their real name/avatar
    ↓
Email/password signup → Supabase stores the account
    ↓
"Forgot password?" → Supabase sends reset email automatically


## WHAT'S FREE
# ─────────────
Netlify free tier:     100 GB bandwidth/month, unlimited sites
Supabase free tier:    500 MB database, 50,000 users/month, 2 projects
Google OAuth:          Free forever

Good for: up to ~5,000 active users with zero cost.


## TROUBLESHOOTING
# ──────────────────
Google login redirects to wrong URL?
  → Check Supabase Auth → URL Configuration → Site URL matches your Netlify URL exactly

"Invalid API key" error?
  → Double-check SUPABASE_URL and SUPABASE_ANON in index.html

Site deploys but shows blank page?
  → Check Netlify deploy logs → ensure publish directory is "public"

Email signup works but can't login?
  → User needs to verify email first (Supabase sends confirmation email)
  → OR disable email confirmation: Supabase → Auth → Email → "Confirm email" → OFF
