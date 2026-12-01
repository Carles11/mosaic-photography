# CLAUDE.md — Mosaic Photography

> AI agent guide for Claude, Cursor, Copilot, and other coding assistants.
> Read this file first. Then read `docs/architecture.md` for deep context.
> For feature-specific work, read only the relevant `docs/features/*.md`.
> **Current work in progress is tracked in `docs/TASKS.md` — check it before starting.**

---

## Project at a Glance

**Mosaic Photography** — Next.js 15 App Router · React 19 · TypeScript · Supabase · AWS S3/CDN · PWA

A public-domain photography gallery. All images CC PDM 1.0.

**Live site:** https://www.mosaic.photography

---

## Quick Commands

```bash
yarn dev          # Start dev server (port 3000)
yarn build        # Production build + sitemap generation (postbuild)
yarn test         # Jest (jsdom, jest.setup.ts)
yarn lint         # ESLint against src/ only
yarn lint:fix     # Auto-fix ESLint issues
yarn analyze      # Bundle analysis build
```

Run a single test file:
```bash
yarn test --runTestsByPath src/context/modalContext/__tests__/ModalProvider.test.tsx --runInBand
```

**Build dependencies:** `NEXT_PUBLIC_SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` required for sitemap scripts.

---

## Path Aliases (tsconfig.json)

```
@/*           →  src/*
@components/* →  src/components/*
@utils/*      →  src/utils/*
```

Always use these aliases. Never use relative `../../` imports across feature boundaries.

---

## Architecture in 60 Seconds

```
src/app/               # Next.js App Router pages (server components by default)
src/components/        # UI components, grouped by feature
src/context/           # React context providers
src/utils/*SSR.ts      # Server-side Supabase data fetchers
src/lib/               # Supabase clients, auth guards, image helpers
src/types/             # Shared TypeScript types (start here for data shapes)
src/hooks/             # Custom React hooks
src/helpers/           # Pure utility functions
scripts/               # Build-time scripts (sitemap generation, image processing)
migrations/            # Supabase SQL migrations
```

**Data flow:** `page.tsx (server)` → `fetchXxxSSR.ts` → Supabase → props → `XxxClient.tsx (client)`

**CDN base:** `https://cdn.mosaic.photography/mosaic-collections/public-domain-collection/{photographer-slug}/{size}/{filename}.webp`

---

## The 10 Rules Every AI Agent Must Follow

1. **Use `src/utils/imageResizingS3.ts` for all image URLs.** Never construct CDN URLs ad hoc. Use `getBestS3FolderForWidth`, `getAllS3Urls`, `getProgressiveZoomSrc`.

2. **Never add manual image preloading.** It was intentionally removed. Next.js `<Image>` with lazy loading is the strategy.

3. **Gallery defaults to `nudity: "nude"`.** Don't change this default without understanding filters in `src/context/settingsContext/filters.tsx`.

4. **Modal work = `src/context/modalContext/`.** Use `useModal` hook. Add new modals to `modalRegistry.ts`. Bodies are lazy-loaded. `#modal-root` div must exist before `ModalProviderLoader` mounts.

5. **Route guards live in `src/lib/auth/auth-guards.ts`.** When making a route protected or public, update only that file.

6. **Auth routes are NOT indexed.** `src/app/auth/layout.tsx` sets `robots.index = false`. Keep it.

7. **SSR data helpers are in `src/utils/*SSR.ts`.** Server components call these. Do not call Supabase directly from client components for initial data.

8. **Structured data is a first-class concern.** Every public page needs metadata export + JSON-LD. See `src/components/seo/JsonLdSchema.tsx`.

9. **Global chrome is in `ClientLayout`.** Don't add bottom nav or header to individual pages.

10. **Filters are persisted.** `FiltersProvider` in `src/context/settingsContext/filters.tsx` saves to `user_profiles.filters` for logged-in users. Don't break persistence.

---

## Key Files by Task

| Task | Read first |
|---|---|
| Add/change a page | `src/app/layout.tsx`, relevant `page.tsx` |
| Gallery changes | `docs/features/gallery.md` |
| Auth changes | `docs/features/auth.md`, `src/lib/auth/auth-guards.ts` |
| Modal changes | `docs/features/modals.md`, `src/context/modalContext/modalRegistry.ts` |
| SEO / structured data | `docs/features/seo.md` |
| Image delivery | `src/utils/imageResizingS3.ts` |
| Photographer pages | `docs/features/photographers.md` |
| New DB table or data | `docs/data-model.md` |
| Coding style | `docs/conventions.md` |
| What we're working on now | `docs/TASKS.md` |
| Recurring routines (new photographer, community contributor, affiliate partner, migration, deploy, mobile release) | `docs/RUNBOOKS.md` |

---

## Environment Variables

```bash
NEXT_PUBLIC_SUPABASE_URL=          # Supabase project URL (browser + server)
NEXT_PUBLIC_SUPABASE_ANON_KEY=     # Supabase anon key (browser)
SUPABASE_SERVICE_ROLE_KEY=         # Supabase service role key (server/scripts ONLY)
NEXT_PUBLIC_SITE_URL=              # https://www.mosaic.photography
```

Never expose `SUPABASE_SERVICE_ROLE_KEY` to the browser.

AWS access and account setup: see docs/AWS_ACCESS.md. Never use root credentials; never print, log or commit access keys.

---

## What NOT to Do

- ❌ Don't construct CDN image URLs manually
- ❌ Don't add image preloading (browser/Next.js handles it)
- ❌ Don't add route guards inline in pages (use `auth-guards.ts`)
- ❌ Don't open modals by rendering them directly (use the modal registry + `useModal`)
- ❌ Don't change `nudity` gallery default without understanding filter persistence
- ❌ Don't put auth pages behind indexable routes
- ❌ Don't call Supabase directly from client components for SSR data
- ❌ Don't skip JSON-LD when adding a new public page

---

## Outreach & social (external hubs)

Outreach and social status live in Carles11/rio-outreach-hub and Carles11/rio-social-hub, not here. Before work on partners, promo codes, users, links, posts or public claims, read `brands/mosaic.md` in both (read-only). Hub hand-offs arrive as entries in `docs/TASKS.md`; when you change a public fact (feature, price, plan), add a dated note under the task so the hub's `facts/mosaic.md` can be updated.

---

## Deep Docs

- `docs/TASKS.md` — active task list for the web project
- `docs/RUNBOOKS.md` — "steps to follow to…" for recurring routines
- `docs/architecture.md` — complete system map
- `docs/features/gallery.md` — gallery, masonry, virtualizer, lightbox
- `docs/features/auth.md` — auth flow, guards, providers
- `docs/features/modals.md` — modal system, registry, lazy loading
- `docs/features/seo.md` — SEO, structured data, sitemaps
- `docs/features/photographers.md` — photographer pages, data, timeline
- `docs/data-model.md` — Supabase tables, data shapes
- `docs/conventions.md` — coding conventions

---

## Workflow (full-automation pilot, since t00, 2026-12-01)

Carles verifies and approves; the agent does code, tests, commits, PRs and docs against GitHub.

- **Where things are:** current state `docs/STATE.md` · queue `docs/NEXT-SESSION.md` · traps `docs/GOTCHAS.md` · money `docs/COSTS.md` · owners `docs/ACCOUNTS.md` · index `docs/ROADMAP.md`. `docs/TASKS.md` stays the history and backlog: append under the task, never rewrite. The mobile repo (`Carles11/mosaic-photography-app`) uses these same docs.
- **Branches:** `tNN-<topic>`, one PR per task. Never push to `main`: every push to `main` deploys to production (Amplify).
- **Merge levels**
  - `auto`: the agent merges on green CI, only when the diff touches nothing but `docs/**` or `README.md`. Never `CLAUDE.md`, `.github/**`, `.claude/**`, `eas.json`, `app.config.*`, `package.json`, the lockfile, migrations, or published content.
  - `ok` (default): Carles's visual ok.
  - `ok+review`: auth, payments, data migrations, workflows, store submissions. A quality review of the PR comes first, with its result in the PR.
- **Before every merge:** confirm through the GitHub API that all checks are green. Log in `docs/STATE.md` every case where a protected `main` would have blocked the merge (red or pending checks, branch behind, direct push).
- **Rollback plan:** every `ok+review` task and every store submission states how it is undone and which signal triggers it.
- **Production incident:** revert first, tell Carles, then record cause and lesson in `docs/GOTCHAS.md`.
- **Evidence:** every PR shows how it was verified (command + output, or screenshots), including "none".
- **Three failures:** after three failed attempts on the same check, stop and hand it to Carles with what was tried.
- **Tests:** never skip, retry or add sleeps to a flaky test. Flag any assertion that was weakened or removed.
- **Production:** agents never hold production credentials (database, live keys). See "What is production" in `docs/STATE.md` before testing anything that writes.
- **Not the agent's:** accounts, plans, billing, store listings, creating tokens or secrets, accepting terms.
- **Language:** everything in the repo is in English.
