# ACCOUNTS — Mosaic

> Who owns each service and where each secret lives. Never a value, an account ID or an email address: this repo is public.
> Owner of everything below: Carles (personal), unless stated. Accounts, plans, billing, store listings, tokens and permissions are his alone.
> Last updated: 2026-12-01 (t00)

| Service | What it is for | Account / plan | Where its secrets live |
|---|---|---|---|
| GitHub | Both repos (public) | `Carles11` | Actions secrets of each repo. The agent cannot list them. |
| AWS | Amplify hosting (Frankfurt), S3 bucket and CDN for images | Account "Mosaic". Details: `docs/AWS_ACCESS.md` | LastPass. Amplify environment variables in the Amplify console. |
| Supabase | Database, auth, storage, one edge function (`delete-user`) | Organisation `Carles_apps`, Free plan, one project (production) | Supabase dashboard; the function's own secrets under Edge Functions → Secrets; `resend_api_key` in Supabase Vault; local `.env` / `.env.local` on Carles's PC |
| Expo / EAS | Builds, OTA updates, simulators | Organisation `carles-labs`, Starter plan (shared with other projects). Carles signs in as his personal user. | Token in Carles's local secrets folder; `EXPO_TOKEN` as an Actions secret of the mobile repo (needed by `preview.yml`) |
| Google Play | Android app | Carles's developer account (one-time fee) | Service account key: a local, git-ignored file on Carles's PC. Not in EAS yet. |
| Apple Developer | iOS app | Personal membership, **not renewed** (2026-11-16). A transfer to the Valhalio company account was considered and is not possible from a lapsed account. | — |
| Sentry | Mobile error monitoring | Carles's organisation | DSN in the mobile repo's `.env` (public by design); auth token in a local `.env.local` |
| Firebase | Mobile analytics | Carles's project | Config files in the mobile repo (public by design) |
| Awin | Affiliate network (TASCHEN, WhiteWall) | Carles's publisher account | Publisher ID as an Amplify variable |
| Resend | Email alerts for new reports | Carles's account, free tier | Supabase Vault |
| Google Search Console, Bing Webmaster, GA4 / GTM, Clarity | Search and analytics | Carles's accounts | No secrets in the repos |
| Domain registrar | `mosaic.photography` | Carles | — |

## Rules

- The agent never receives production credentials: no database password, no service role or secret key, no live keys.
- Carles creates every token and secret and types it where it lives. It is never pasted into a chat, a PR or a doc.
- If a token is rotated, update every place listed in its row.
- Outreach and social accounts are documented in the hubs (`rio-outreach-hub`, `rio-social-hub`), not here.
