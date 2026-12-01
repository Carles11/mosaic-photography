# COSTS — Mosaic

> What Mosaic costs and what could start costing. Source for the figures: `docs/TASKS.md` Task 5 and `docs/strategy/2026-10-keep-or-kill.md`.
> Carles's rule (2026-10-23): Mosaic must at least cover its costs by about May 2027.
> Changing plans or billing is Carles's alone.
> Last updated: 2026-12-01 (t00)

## Fixed costs (as of 2026-11-06)

| Item | Cost | Notes |
|---|---|---|
| AWS (Amplify hosting, S3, CDN transfer) | about $13/month incl. VAT | Firewall removed 2026-10-24 (saved about $28/month). Budget alert `mosaic-monthly` at $30. |
| Domain | $51.68/year | |
| Supabase | $0 | Free plan |
| Google Play | $0 | Paid once |
| Apple Developer | $0 from 2026-11-16 | $99/year, not renewed |
| **Total** | **about $25.50/month** (as calculated on 2026-11-06, before the Apple decision) | |

Revenue so far: $0.

## Costs the automation can trigger

| Trigger | What it costs | Guard |
|---|---|---|
| Amplify build | Build minutes; every push to `main` builds, docs-only included (about 4 minutes each) | Batch docs changes into fewer merges |
| Amplify previews (t05) | One more build per PR push | Decide per-PR previews with the cost in view |
| EAS builds | Build credit of the shared Expo Starter plan (`carles-labs`) | Ask Carles before every build; one authorised on 2026-12-01 for t06 |
| Expo Simulators | 60 minutes per cycle included, shared by all `carles-labs` projects; then $0.10/minute | Shared counter; warn at 45, stop and ask at 60; sessions capped at 15 minutes |
| EAS Update | Counted against the plan's monthly active users | Low today |
| GitHub Actions | $0 (public repos) | Would cost minutes if a repo became private |
| A second Supabase project (t04) | $0 on Free while the organisation has a free slot; branching needs a paid plan | Decide in t04 |
| Resend (report alerts) | $0 on the free tier | One email per report |

## Hidden-cost check (2026-12-01)

- No cron jobs, no scheduled functions.
- ISR: `revalidate = 86400` on two pages, 3600 on the photographer `.md` route. Negligible at the current traffic.
- One database trigger calls out through `pg_net` (report alerts).
- A stale second Amplify branch (`beta-deploy`) is still connected; it only costs when it builds.
