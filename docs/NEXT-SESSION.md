# NEXT-SESSION — Mosaic queue

> One task per session, top to bottom unless Carles reorders. State is in `docs/STATE.md`.
> Open items from `docs/TASKS.md` (Tasks 1–5, the Task 4 "Later" list) stay there; they get the fields below when Carles schedules them. Nothing moves here from `docs/IDEAS.md` without his decision.
> Last updated: 2026-12-31 (t13 and t14 queued)

## Task format

Every task has: **Goal** · **Out of scope** · **accepted on** (CI output, web preview, live site, development build on simulator, physical device) · **model** · **effort** · **merge** (`auto` | `ok` | `ok+review`) · **run** (`attended` | `unattended`).
`ok+review` tasks and store submissions also state **Rollback** and the **signal** that triggers it.

Models: Opus by default; Fable only for plans, architecture or what Opus could not solve; Sonnet for small, well-bounded tasks; Haiku only to search and read.

Physical-device checks are grouped into one pass for Carles at the end of a batch: magic-link login, password reset, one universal link, saving an image to the phone gallery, installing from Google Play.

---

> **Order (Carles, 2026-12-31):** the next session runs **t13** (read-only research). t01 step 4 follows it and still comes before every other code task. t14 waits for Carles's go after t13.

## t01 — Security task (in progress, first)

- **Goal:** close the security task found in the 2026-12-01 audit. Steps and details are in the Claude project doc `claude/2026-12-01-t01-plan-y-anexo.md`, not in this public repo. Step 1 done (Carles, 2026-12-01). Steps 2 (t02) and 3 done 2026-12-01. Next: step 4 (mobile). Before step 5: the throwaway-account deletion check (t02) must pass, because the function now uses the new secret key.
- **Out of scope:** schema or RLS changes.
- **accepted on:** live site + the Google Play app on a physical device.
- **model:** opus · **effort:** high · **merge:** ok+review · **run:** attended
- **Rollback:** every step before the last one is reversible from the Supabase dashboard. **Signal:** the site or the app stops loading data.

## t02 — Account-deletion function: auth check in the function code (PR open)

- **Status 2026-12-01:** mobile PR #3 merged; function deployed from the dashboard; "Verify JWT with legacy secret" switched off; a made-up token gets `401 Invalid access token` (dashboard Test panel). **Still open:** deleting a throwaway account in a development build, added to the grouped device/simulator pass (t06).

- **Goal:** the `delete-user` edge function does its own auth check with Supabase, as the new Supabase key system requires, so the dashboard's legacy JWT verification can be switched off. Runs inside t01, before its final steps.
- **Out of scope:** other functions, the app's delete-account UI.
- **accepted on:** development build on simulator, with a throwaway account.
- **model:** opus · **effort:** medium · **merge:** ok+review · **run:** attended (Carles deploys the function)
- **Rollback:** redeploy the previous function version from the Supabase dashboard. **Signal:** deleting a throwaway account fails.

## t03 — Mobile: typecheck and lint green, then into CI

- **Goal:** `npx tsc --noEmit` and `npm run lint` pass on `master` (fix the two config errors and the 3 real type errors) and both run in the mobile `ci.yml`.
- **Out of scope:** new tests, refactors, behaviour changes.
- **accepted on:** CI output.
- **model:** sonnet · **effort:** medium · **merge:** ok · **run:** unattended

## t04 — Development database

- **Goal:** decide and set up a database that is not production (second Supabase project or Supabase branching), starting with a dump of the base schema, which is not in `migrations/`. Previews and development builds point to it.
- **Out of scope:** copying real user data.
- **accepted on:** a preview reading the new database.
- **model:** fable (plan), then opus · **effort:** medium · **merge:** ok+review · **run:** attended
- **Rollback:** point the preview variables back. **Signal:** previews fail to load data.

## t05 — Web preview per PR

- **Goal:** every web PR gets a preview URL. Enable Amplify previews (or choose another route), give previews their own variables, make `postbuild` skip IndexNow outside `main`, (the stale `beta-deploy` Amplify branch is disconnected by Carles, decided 2026-12-01).
- **Out of scope:** changing the hosting provider.
- **accepted on:** a test PR showing its preview URL.
- **model:** opus · **effort:** medium · **merge:** ok+review · **run:** attended
- **Rollback:** disable previews in the Amplify console; revert the script change. **Signal:** production build fails or sitemaps change unexpectedly.

## t06 — Mobile preview end to end

- **Goal:** fix the `preview.yml` message (GOTCHAS: `#` breaks the action's parsing), build the Android development build for runtime 1.4.1 (authorised 2026-12-01) and prove `preview.yml` end to end: PR → EAS update on branch `pr-<n>` → opened in the development build on an Expo Simulator.
- **Out of scope:** iOS, store builds.
- **accepted on:** development build on simulator.
- **model:** opus · **effort:** medium · **merge:** ok · **run:** attended (uses build credit and simulator minutes)

## t07 — Safer store submissions and OTA targeting

- **Goal:** `eas.json` submits Android to the `internal` track; `runtimeVersion` moves to the `fingerprint` policy with the next store build.
- **Out of scope:** publishing a release.
- **accepted on:** diff review; proven on the next store build.
- **model:** opus · **effort:** medium · **merge:** ok+review · **run:** attended
- **Rollback:** revert the PR before the next build. **Signal:** an OTA does not reach the build it was meant for.

## t08 — Migrations in CI on merge

- **Goal:** production migrations run only in CI when a PR merges, with a migrations ledger. Depends on t04.
- **Out of scope:** rewriting old migrations.
- **accepted on:** the development database.
- **model:** opus · **effort:** high · **merge:** ok+review · **run:** attended
- **Rollback:** the reverse migration shipped with each migration. **Signal:** the migration job fails or the site errors after a merge.

## t09 — Mobile repo clean-up

- **Goal:** remove `apk_extracted/` and `config.txt` (nothing references them), add `.gitattributes` (LF), fix `.easignore` only after the build no longer depends on it (see GOTCHAS).
- **Out of scope:** app code.
- **accepted on:** CI output + `eas build:inspect`.
- **model:** sonnet · **effort:** medium · **merge:** ok+review (`.easignore` changes what a store build contains) · **run:** attended
- **Rollback:** revert the PR. **Signal:** `eas build:inspect` shows a missing `.env`.

## t10 — RUNBOOKS: rollback routine

- **Goal:** write the rollback steps for web, OTA and store builds into `docs/RUNBOOKS.md` (from the table in `docs/STATE.md`).
- **Out of scope:** automating them.
- **accepted on:** reading.
- **model:** sonnet · **effort:** medium · **merge:** auto · **run:** unattended

## t11 — Mobile: Sentry noise

- **Goal:** stop sending one Sentry event on every app start and stop sending default personal data.
- **Out of scope:** changing the monitoring provider.
- **accepted on:** development build on simulator.
- **model:** sonnet · **effort:** medium · **merge:** ok · **run:** unattended

## t12 — Verify that IndexNow really fires on production builds

- **Goal:** `scripts/indexnow.ts` only submits when `NODE_ENV` is `production`, and `NODE_ENV` is not among the Amplify variables. Read one production build log and confirm whether the submission runs; fix if it does not. Also remove or repair `/api/indexnow`, which cannot read its secret at runtime.
- **Out of scope:** sitemap changes.
- **accepted on:** the `[IndexNow]` line in an Amplify build log.
- **model:** sonnet · **effort:** medium · **merge:** ok · **run:** attended (Carles reads the log)

## t13 — Why Google brings no users, and a plan for the nude niche on the web (next session)

- **Goal:** one research report, `docs/research/<date>-google-and-nude-niche.md`, that answers two questions with data and ends in a ranked list of proposed tasks for Carles to choose from.
  1. **Why does Google send almost no visitors?** Known so far (Task 3, Task 5): −83 % impressions after the June 2026 spam update; Google 347 query clicks against Bing's 21.3K in 12 months; the homepage takes 330 of 334 search clicks. To check: indexing and crawl state per page type, SafeSearch classification of the site, whether the age-gate dialog is treated as an interstitial, which queries show impressions without clicks, what the sites that do rank for "vintage / public domain nude photography" have that Mosaic lacks (content depth, links, page types), and whether the 2026-10 fixes moved anything.
  2. **How can the web use the nude niche better?** Starting points: `docs/IDEAS.md` Idea 2 and option I in `docs/strategy/2026-10-keep-or-kill.md` §6. Candidate page types and queries (per photographer, per period, per technique, artist reference), with search demand where it can be measured.
- **Out of scope:** any code or content change; the mobile app (Carles, 2026-12-31: web only); anything that makes the nude content look less documentary (no sexualised wording, no AI on nude images, nothing adult-adjacent); the 18 images flagged `exclude_from_index` stay out of search.
- **accepted on:** reading the report.
- **model:** fable · **effort:** high · **merge:** auto (docs only) · **run:** attended (Carles signs in to Google Search Console and Bing Webmaster Tools in Chrome; the agent reads, changes nothing there)
- **Method:** the `seo-audit` skill (read-only) on the live site, plus Search Console and Bing data for the last 16 months.

## t14 — Money test: paid print files, then a book (waits for Carles's go after t13)

- **Idea (Carles, 2026-12-31):** put a price on the photographs; buying several earns the Mosaic book, which is also sold on the site at a fixed price. Carles lays the book out in Affinity as a separate project.
- **Proposed shape (agent, not decided):** screen sizes stay free (search traffic depends on "free"); the paid product is the print-quality file, sold as a pack per photographer, non-nude first. First reward: a digital book (PDF) per photographer. The printed book follows only after sales, print-on-demand, cheaper for earlier buyers. Web only: in the app, digital goods must use store billing.
- **Goal of the first session:** a plan, not code: check the nudity policies of payment providers and print-on-demand printers that work with Carles's German business, choose a hosted checkout (no payment code in the repo for the test), fix pack contents and price, and a waiting list for the book.
- **Out of scope:** the mobile app; charging for access to the images themselves; the 18 flagged images in any paid product or book; accounts, plans and terms (Carles's).
- **accepted on:** reading the plan. Any build that follows is its own `ok+review` task with a payments sandbox.
- **model:** fable (plan) · **effort:** medium · **merge:** auto (docs only) · **run:** attended
- **Ties to:** Task 5 option E and B; checkpoint 2027-02-28 (at least 1 sale).

---

## Pilot tasks (method experiments, each its own task)

## p1 — `Stop` hook

- **Goal:** typecheck + lint must pass before a turn ends.
- **Out of scope:** tests in the hook.
- **accepted on:** a test session showing the hook blocking a broken turn.
- **model:** sonnet · **effort:** medium · **merge:** ok+review (`.claude/**`) · **run:** attended
- **Rollback:** remove the hook entry. **Signal:** sessions cannot end.

## p2 — `SessionStart` hook

- **Goal:** install dependencies at session start, only when `CLAUDE_CODE_REMOTE` is set.
- **Out of scope:** local sessions.
- **accepted on:** a cloud session starting with dependencies installed.
- **model:** sonnet · **effort:** medium · **merge:** ok+review (`.claude/**`) · **run:** attended
- **Rollback:** remove the hook entry. **Signal:** cloud sessions fail to start.

## p3 — Test-output filter hook

- **Goal:** a hook that reduces test output to the failures. Measure with `/context` before and after and put both numbers in the PR.
- **Out of scope:** changing the tests.
- **accepted on:** the two measurements.
- **model:** sonnet · **effort:** medium · **merge:** ok+review (`.claude/**`) · **run:** attended
- **Rollback:** remove the hook entry. **Signal:** a failing test no longer shows in the output.

## p4 — One bounded task with `/goal`

- **Goal:** run one existing task with `/goal`: measurable end state, how it is proven, what must not change, at most 20 turns. Candidate: t03.
- **Out of scope:** anything outside the chosen task.
- **accepted on:** as the chosen task.
- **model:** opus · **effort:** medium · **merge:** ok · **run:** unattended

## p5 — One task in a claude.ai/code cloud session with Auto-fix

- **Goal:** run one existing task in a cloud session with Auto-fix and record what it fixed on its own. Candidate: t11.
- **Out of scope:** anything outside the chosen task.
- **accepted on:** as the chosen task.
- **model:** opus · **effort:** medium · **merge:** ok · **run:** unattended

## p6 — Simulator pass through the Expo connector

- **Goal:** one simulator verification through the Expo connector instead of eas-cli, compared on tokens and time per verified PR. Needs t06.
- **Out of scope:** iOS.
- **accepted on:** development build on simulator.
- **model:** opus · **effort:** medium · **merge:** ok · **run:** attended
