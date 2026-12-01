# GOTCHAS — Mosaic (web + mobile)

> Traps that already cost time, or will. One entry per trap: what happens, why, what to do.
> After a production incident, add the cause and the lesson here.
> Last updated: 2026-12-01 (t00)

## Web

- **Every push to `main` is a production deploy.** Amplify builds and publishes on each push, docs-only commits included (about 4 minutes, and `postbuild` rewrites the sitemaps with new `lastmod` dates). There is no staging step between merge and live.
- **`yarn build` needs the production service role key.** `postbuild` runs the sitemap scripts (service role key) and `scripts/indexnow.ts`. That is why CI does not build. To build without them: `yarn next build`.
- **Server-only variables are not available at request time on Amplify** unless `amplify.yml` writes them into `.env.production` (today only `AWIN_PUBLISHER_ID`). A new runtime variable must be added to that `grep` line, or the route silently behaves as if it were unset.
- **Sitemap scripts fail on purpose.** On any Supabase error or an empty result they exit 1, the Amplify build fails and the previous deployment stays live. A red build after a database problem is the safety net, not a bug.
- **Node versions differ.** `.nvmrc` says 20, Amplify and CI use 22. On Node 20 the scripts that use `@supabase/supabase-js` need `NODE_OPTIONS=--experimental-websocket`.
- **Use `yarn tsc`, never `npx tsc`** (RUNBOOKS routine 3).
- **History was rewritten on 2026-10-20** (snapshot purge, Task 4 #1). Never push from a clone made before that date; re-clone.
- **Amplify variables apply to every connected branch.** A second branch or a preview gets the production keys unless it has its own overrides.
- **Changing an Amplify variable deploys nothing.** The new value is used only by the next build: redeploy `main` (Deployments → "Redeploy this version") and check the live site.
- **Leftovers from other hosts** are still in the repo and are not used: `vercel.json`, the `vercel-build` and `pages:build` scripts, `next-sitemap.config.js`, `workspaces.json`. Do not wire anything to them.

## Mobile

- **The app does not run in Expo Go.** It loads native modules Expo Go does not ship. Visual checks need a development build whose runtime matches the code.
- **`runtimeVersion` is a hand-maintained string.** An OTA reaches every store build with that string, even if its native code differs. Before any `eas update`, follow "OTA safety" in RUNBOOKS routine 6. This already went wrong once (Android 1.4.0, corrected by the 1.4.1 bump on 2026-11-11).
- **An OTA from `master` (runtime 1.4.1) does not reach iOS 1.4.0.** An iOS fix needs an update published on runtime 1.4.0 from a branch at the iOS build's commit.
- **`.easignore` patterns are broken, and the build depends on it.** A formatter rewrote them as Markdown (`.env\*`, `_.pem`, `_.jks`, …), so they ignore nothing. The committed `.env` reaches EAS only because of that, and it carries the Supabase variables the app needs at start. "Fixing" the pattern to `.env*` would ship a store build that cannot reach Supabase. Move the variables to the EAS `production` environment first, check with `eas build:inspect`, then fix the file (t09).
- **Publish OTAs without `--environment`.** The `EXPO_PUBLIC_*` variables come from the committed `.env`, not from an EAS environment.
- **Android submissions go to 100 % of users at once** (`eas.json`, track `production`) and Google Play cannot downgrade. Until t07, a store build is only submitted after it was tested as an internal build.
- **EAS build artifacts expire after about 30 days.** The store keeps its own copy; EAS does not.
- **Typecheck and lint do not run today** (config errors), so a green mobile CI only means "the bundle builds" until t03.
- **openCode under WSL writes CRLF**; the repo is LF. A file can show as fully modified with no real change. Check with `git diff --ignore-cr-at-eol` before trusting the diff.
- **`preview.yml` fails after publishing** (seen on mobile PR #3). `expo/expo-github-action/preview` splits the command itself, and the `#` in `--message "PR #3"` swallows the rest, including the `--json` the action appends. The update is published; parsing its output fails, so no PR comment. Fix: a message without `#` or spaces, e.g. `--message pr-<n>` (t06).
- **Play service account key is a local file** on Carles's PC (git-ignored). CI cannot submit to Google Play until it is uploaded to EAS credentials.

## Shared database (Supabase)

- **There is only production.** See "What is production" in `docs/STATE.md`.
- **The base schema is not in `migrations/`** (numbering starts at 002; the first tables were created by hand). The database cannot be rebuilt from the repo yet (t04).
- **The Free plan has no automatic backups.** Before a risky migration, export the affected table to CSV outside git, as done for 013.
- **Web and mobile read the same tables.** A column change needs both checked; the store app cannot be updated instantly.
- **Never add `net` or `vault` to the exposed schemas** (RUNBOOKS routine 7).
- **The dashboard's Code tab is empty for functions deployed with the CLI.** Pasting there needs a new `index.ts` ("Add File") first; download the current version before deploying (done for `delete-user`, 2026-12-01).
- **Supabase retires the legacy API keys in early 2027** (dashboard notice, seen 2026-12-01). The move to the new keys is part of t01.

## Working method

- **Expo Simulators minutes are shared by the whole `carles-labs` organisation**, not per project. Read the shared counter before a session and update it right after stopping one.
- **Never `source` a secrets file.** Validate the line and read the value; a malformed line once printed a token into a chat.
- **The GitHub Actions secrets API is not readable by the agent.** Whether a secret such as `EXPO_TOKEN` exists can only be seen from a workflow run or by Carles.
