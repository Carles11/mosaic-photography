# STATE — Mosaic (web + mobile)

> The current, true state in one page. Update it at the end of every session.
> History and findings stay in `docs/TASKS.md`. The queue is `docs/NEXT-SESSION.md`.
> This repo is public: no secrets, account IDs or email addresses here.
> Last updated: 2026-12-31 (queue change only; the facts below were checked 2026-12-01)

## Phase

Migration to full-automation, pilot project for the method. t00 (this working layer) was merged by Carles on 2026-12-01: web PR #1 (`a921060`), mobile PR #2 (`60f070c`). The production build that followed is live (site answers 200, sitemap index `lastmod` 2026-12-01T18:01Z).
**t01 comes first and is in progress (steps 1–3 done 2026-12-01; step 2 = t02, mobile PR #3 merged and deployed):** a security task whose details are deliberately kept out of this public repo until it is closed. They are in the Claude project docs `claude/2026-12-01-t01-plan-y-anexo.md` (plan) and `claude/2026-12-01-auditoria-full-automation.md` (audit).

## Repos

| Repo | Default branch | Deploys on merge |
|---|---|---|
| `Carles11/mosaic-photography` (web, this repo) | `main` | **Yes.** Every push to `main` builds and deploys production on AWS Amplify (about 4 minutes), docs-only commits included. |
| `Carles11/mosaic-photography-app` (mobile) | `master` | No. OTA updates and store builds are separate, manual steps. |

Both repos are public. Neither default branch is protected (see the log at the end).

## What is production

- **One Supabase project, and it is production.** There is no development database. Local `yarn dev`, development builds and any preview read and write production data.
- Until t04 is done: **never test a destructive write outside a throwaway account**, and never test "delete account" with a real one.
- Amplify environment variables apply to all branches, so any Amplify branch build gets the production keys.
- No payments exist in either codebase. The payments-sandbox rule starts the day payments are added.
- Agents never hold production credentials. Migrations are still run by Carles in the Supabase SQL editor (RUNBOOKS routine 4) until t08.

## Checks today (run 2026-12-01 on the default branches)

| Repo | Typecheck | Lint | Tests | CI on PRs |
|---|---|---|---|---|
| Web | `yarn tsc --noEmit` passes | 0 errors, 2 warnings | 5 suites, 14 tests pass | `ci.yml` (added in t00) |
| Mobile | fails on config (`ignoreDeprecations` value), then 3 real type errors | fails on config ("Cannot redefine plugin import") | none exist | `ci.yml` checks only that the Android bundle builds; typecheck and lint join in t03 |

## Web hosting (AWS Amplify, Frankfurt)

- Connected branch: `main` only (production, `www.mosaic.photography`). The stale `beta-deploy` branch was disconnected on 2026-12-01 (Carles's decision; the Git branch is untouched).
- PR previews: **disabled** on both branches.
- Rollback: Amplify console → branch `main` → Deployments → pick the previous one → "Redeploy this version". Carles only; the agent has no AWS access.
- Since 2026-12-01 (t01 step 3) `NEXT_PUBLIC_SUPABASE_ANON_KEY` holds the Supabase publishable key and `SUPABASE_SERVICE_ROLE_KEY` the secret key (names unchanged). Production redeployed (deployment 183) and checked live.
- Environment variable names (values live in the Amplify console): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `INDEXNOW_KEY`, `INDEXNOW_ADMIN_SECRET`, `AWIN_PUBLISHER_ID`, `NEXT_PUBLIC_BUILD_ID`, `NODE_VERSION`. `NODE_ENV` is not set there (see t12).

## Mobile: stores and EAS (checked 2026-12-01)

| | Android | iOS |
|---|---|---|
| Store | Google Play, production track | App Store, listing still visible |
| Live version | 1.4.1 (31), updated 2026-11-11 | 1.4.0 (47) |
| Runtime | 1.4.1 | 1.4.0 |
| Built from | `ea43235` | `36a3cb8` |
| Outlook | stays | Apple Developer membership not renewed (decision 2026-11-16): the listing will go down; no store builds or submissions without it |

- Expo organisation: `carles-labs` (Starter plan). Project slug `mosaic-photography-app`.
- Channels → branches: `production`, `preview`, `development`. None is protected.
- Last updates on `production`: group `abc21b91` (2026-11-10, iOS only, runtime 1.4.0) and group `65659862` (2026-09, Android + iOS, runtime 1.4.0). **No update exists for runtime 1.4.1.**
- `runtimeVersion` is a hand-maintained string in `app.config.js`. `master` is 1.4.1, so an OTA from `master` reaches Android 31 only.
- The app does not run in Expo Go (native modules). Everything visual is accepted in a development build. The existing Android development build is runtime 1.4.0; a new one for 1.4.1 is authorised (2026-12-01) and is t06.
- `preview.yml` (mobile repo) publishes each PR as an EAS Update on branch `pr-<n>`. It skipped itself on mobile PR #2 because `EXPO_TOKEN` was missing. **Carles added `EXPO_TOKEN` as an Actions secret on 2026-12-01**; confirmed on mobile PR #3: the update is published on branch `pr-3`, but the step then fails (see GOTCHAS, fixed in t06), so the PR comment with the QR code is not posted yet.
- Expo Simulators: available for `carles-labs`. The minute counter is shared by all projects and lives outside the repos (`expo-sim-usage.md` in Carles's secrets folder). Mosaic sessions so far: none.

## Rollback today

| What breaks | How it is undone | Written in RUNBOOKS |
|---|---|---|
| Web code | Amplify "Redeploy this version" on the previous deployment, or `git revert` + merge | No (t10) |
| Web build fails | Nothing to do: Amplify keeps the previous deployment | Yes |
| DB migration | The rollback block inside the migration (only 011, 013, 014 have one). No automatic backups on the Free plan. | Partly |
| Bad OTA, iOS 1.4.0 | `eas update:republish --group <previous group>` | No (t10) |
| Bad OTA, Android 1.4.1 | `eas update:rollback` (back to the code inside the build; there is no earlier group) | No (t10) |
| Bad Google Play build | No way back: submissions go to 100 % of users at once and Play cannot downgrade. Fix forward. (t07) | No |

## Decisions (Carles, 2026-12-01)

- t01 runs before everything else.
- Two sibling t00 PRs, one per repo; the shared working docs live in this repo.
- Development database: go with the recommendation, decided inside t04.
- Branch protection: stay in logging mode for now; decide again once CI is stable in both repos (after t03).
- A new Android development build (runtime 1.4.1) is authorised.

## Decisions (Carles, 2026-12-31)

- The next session is t13: research into why Google sends almost no visitors and how the web can use the nude niche better. Web only, not the mobile app.
- His idea of paid photographs plus a Mosaic book is queued as t14 (plan first); it waits for his go after t13.

## Log: cases where a protected default branch would have blocked a merge

| Date | Repo | PR / commit | What would have blocked | What happened |
|---|---|---|---|---|
| 2026-12-01 | mobile | PR #3 (t02) | `preview / update` red: workflow bug, unrelated to the diff (GOTCHAS, t06) | merged with Carles's ok (`bundle` green) |
