# Analytics plan · teddy bed ("Daily Equation" clone)

## What we're actually building and why

In one sentence: A daily sync pipeline that pulls my Shopify, Meta, and
Google numbers into my Supabase DB every morning and computes the blended
metrics — MER (blended ROAS), CAC, total spend, total revenue — so I can
open one screen and know whether the whole business made money yesterday,
instead of logging into three ad platforms and doing the math in my head.

Who it's for: me as the operator. I currently see Shopify revenue in one
place, Meta ad spend in another, and Google spend/traffic in a third, with
no single blended view. The "equation" (revenue ÷ total ad spend across
all channels) is the number that actually tells me if I'm profitable, and
nothing shows it to me today.

What we are deliberately NOT building: no per-creative breakdowns, no
attribution modelling, no forecasting, no multi-tenant SaaS. Just clean
daily account-level rows and the blended view on top. If it isn't
load-bearing for "did I make money yesterday, blended across channels,"
it's out.

## Decisions locked in

- **Granularity:** daily, account-level. One row per source per day.
  (Campaign/product breakdowns are a later phase, not now.)
- **Sync engine:** Vercel Cron. The sync is an API route in the
  `hoffsdaman/teddy-bed-app` repo, hit on a schedule by Vercel. Reuses
  the existing deploy pipeline and env vars — no new platform.
  - Tradeoff accepted: Vercel Hobby cron runs once/day with execution
    time limits. Fine for daily account-level. If we outgrow it, the same
    logic lifts into a Supabase Edge Function unchanged.
- **Sources in first slice:** all three (Shopify, Meta, Google). Shopify
  and Meta can be built and verified against live data immediately;
  Google is blocked on credentials (see Blockers).
- **Home of the code:** `hoffsdaman/teddy-bed-app` (the app repo), NOT
  this docs repo. This file is the plan only.

## The stack (what this build touches)

- Supabase project `iayjntfhewozbqxbjptz` — new tables + a view.
- Vercel project `code-projects` — new API routes + cron schedule.
- Shopify Admin API — orders/revenue. (Store already connected.)
- Meta Marketing API — ad spend/clicks/impressions. (Account connected.)
- Google Ads API + GA4 Data API — spend/clicks + sessions/conversions.
  NOT connected yet.

## Schema

One table, upserted idempotently on `(date, source)` so re-running a day
never double-counts.

```sql
create table metrics_daily (
  date        date not null,
  source      text not null,      -- 'shopify' | 'meta' | 'google'
  spend       numeric default 0,  -- ad spend (0 for shopify)
  revenue     numeric default 0,  -- attributed / total revenue
  orders      int     default 0,
  sessions    int     default 0,  -- from GA4 mainly
  clicks      int     default 0,
  impressions int     default 0,
  synced_at   timestamptz default now(),
  primary key (date, source)
);
```

The "equation" is a view on top:

```sql
create view blended_daily as
select
  date,
  sum(revenue)                                as total_revenue,
  sum(spend)                                  as total_ad_spend,
  sum(orders)                                 as total_orders,
  round(sum(revenue) / nullif(sum(spend),0), 2)   as blended_roas,  -- MER
  round(sum(spend)   / nullif(sum(orders),0), 2)  as blended_cac
from metrics_daily
group by date;
```

RLS: `metrics_daily` is server-side only, written with the service key.
The dashboard reads `blended_daily` server-side too. No client ever sees
the raw keys — same rule as the rest of the app.

## Build order

Each step waits for approval before the next, same as the product plan.

1. **Schema** — create `metrics_daily` + `blended_daily` in Supabase.
2. **Shopify leg** — `/api/sync/shopify`: pull yesterday's orders +
   revenue via Admin API, upsert one row. Verify against live store.
3. **Meta leg** — `/api/sync/meta`: pull yesterday's spend/clicks/
   impressions via Marketing API, upsert one row. Verify against live
   ad account.
4. **Google leg** — `/api/sync/google`: Google Ads (spend/clicks) + GA4
   (sessions). Blocked until credentials arrive.
5. **Cron** — `vercel.json` schedules `/api/sync/daily`, which runs all
   three legs for yesterday's date. Add a secret header so only Vercel
   Cron can trigger it.
6. **Dashboard** — a `/admin/analytics` page reading `blended_daily`:
   yesterday's blended ROAS, CAC, spend, revenue, plus a simple trend.

## Blockers (need from operator before that leg can build)

- **Google Ads:** Developer Token, OAuth2 client ID + secret, a refresh
  token, and the Ads Customer ID. For daily spend/clicks/impressions.
- **GA4:** the GA4 Property ID and a service-account JSON (property
  granted Viewer). For sessions/conversions.

These go in the app `.env.local` + Vercel env vars, same pattern as the
Supabase and Resend keys. Shopify and Meta need nothing new — already
connected.

## Definition of Done

- `metrics_daily` and `blended_daily` exist in Supabase.
- The daily cron runs unattended and writes one row per source per day.
- Re-running any day is idempotent (no duplicate rows, no double counts).
- Shopify revenue/orders in the table match what I see in Shopify admin
  for the same day.
- Meta spend in the table matches Meta Ads Manager for the same day.
- Google spend + GA4 sessions match their dashboards for the same day.
- `/admin/analytics` shows yesterday's blended ROAS, CAC, spend, and
  revenue without me opening any ad platform.

## Success Criteria

- One screen answers "did the business make money yesterday, blended
  across all channels" — the thing no current screen answers.
- The blended numbers reconcile to each source platform within rounding.
- The pipeline runs on its own every morning; I never touch it or the
  database by hand to get a day's numbers.
```
