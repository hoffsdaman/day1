# Project Catalog

## Stack (already installed and wired — record the values)
- GitHub repo: docs → hoffsdaman/day1 (this folder). App code → hoffsdaman/teddy-bed-app (private).
- Vercel project: code-projects (team teddy-bed) — live at https://code-projects-three.vercel.app. Git-connected to hoffsdaman/teddy-bed-app → pushes to main auto-deploy.
- Domain: using Vercel subdomain https://code-projects-three.vercel.app. Custom domain www.teddybed.com.au NOT connected yet.
- Supabase project: iayjntfhewozbqxbjptz ("Hello World"), linked via CLI
- Supabase URL: https://iayjntfhewozbqxbjptz.supabase.co
- Supabase service key: set in app .env.local + Vercel (Sensitive). Value not stored here.
- Resend account: ✅ set up. Sending domain teddybed.com.au VERIFIED (Cloudflare DNS). API key + RESEND_FROM (hello@teddybed.com.au) + RESEND_NOTIFY_TO (hoffsmail@gmail.com) in app .env.local + Vercel. Email wired on form submit.

## Build (filled as we go)
- Plan written: [done]
- Build 1 (small) status: ✅ (2026-08-31) — schema + RLS, live contact form, admin auth + leads page, deployed & verified end-to-end
- Admin account seeded: ✅ with email hoffsmail@gmail.com
- Build 2 (all) status: ✅ (2026-08-31) — admin back-end (People directory searchable, all inquiries + working stage pipeline, activity_log on every change, person detail with full history, Orders add+list, Newsletter) AND Resend email (confirmation to visitor + notification to operator on form submit). Verified end-to-end.
- Resend domain verified: ✅ teddybed.com.au verified in Resend; confirmation + notification emails wired and tested

# How to use this catalog

You are my engineering partner. Before any task or /goal command:
1. Read this entire CLAUDE.md AND Working Files/product-plan.md.
2. Identify which catalog + plan items the task requires.
3. If any required item is [pending] or empty, STOP and tell me what to
   fill in. Use plain English: "I need X to do this. Please Y."
4. Don't proceed until every required item is filled.
5. After the task succeeds, update the catalog with new state.

Required items by task:
- /goal build 1 (small) → product-plan.md complete
- /goal build 2 (all) → product-plan.md + Build 1 complete + Resend domain verified
- Any deploy → GitHub + Vercel + Domain confirmed
