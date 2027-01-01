# TASKS — Mosaic Photography (web)

> Working task list for the Next.js web app. Read `CLAUDE.md` first, then the
> feature doc named in each task.
>
> **Scope:** these tasks are written against the **web** project. Once a task is
> done here, the same change is ported to the mobile app project — see
> "Porting to mobile" at the bottom.
>
> Status legend: `[ ]` todo · `[~]` in progress · `[x]` done
> Last reviewed: 2026-12-01

---

## Task 1 — Add more photographers to the collection

`[~]` **Goal:** grow the public-domain collection beyond the current **14 photographers / ~1010 indexed images**.

**Current roster** (from `public/sitemap-0.xml`): brady, brigman, cameron,
de-la-vaudère, demachy, durieu, holland-day, hudson-white, moulin, stieglitz,
von-bucovich, von-gloeden, von-plueschow, weston.
All 14 also have timeline data in `src/lib/timeline/photographersTimelines.ts`.

### Where the data lives

| Piece | Location |
|---|---|
| Photographer rows | Supabase `photographers` (`id, name, surname, author, biography(_md), intro(_md), birthdate, deceasedate, origin, slug, website, instagram`) |
| Image rows | Supabase `images_resize` (`base_url, filename, author, title, description, orientation, width, height, color, nudity, gender, year, print_quality`) |
| Files | S3/CDN `.../public-domain-collection/{author}/{originals,originalsWEBP,w400,w600,w800,w1200,w1600}/` |
| Page | `src/app/photographers/[surname]/page.tsx` |
| Fetchers | `src/utils/fetchPhotographerByIdSSR.ts`, `fetchPhotographersBasic.ts`, `fetchPhotographersWithFeaturedSSR.ts` |
| Timeline | `src/lib/timeline/photographersTimelines.ts` |

### Steps per photographer

1. Pick a public-domain photographer (CC PDM 1.0 / clearly PD source) and gather originals.
2. Insert the row in `photographers`. `author` **must** match the S3 folder name and the image filename prefix.
3. Upload originals to `{author}/originals/` on S3.
4. Run, in order:
   - `scripts/adding-new-photographers/1-convert-originals-to-webp.mjs`
   - `scripts/adding-new-photographers/2-generate-responsive-sizes.mjs`
   - `scripts/adding-new-photographers/3-generate-supabase-csv.py`
5. Import the generated CSV into `images_resize`.
6. Add a portrait as `000_aaa_{author}.webp` (filtered out of the gallery, used on cards).
7. Optionally add timeline entries to `photographersTimelines.ts`.
8. `yarn build` → `postbuild` regenerates `sitemap-0`, `image-sitemap`, the `sitemap.xml` index and pings IndexNow.

### Naming rules (do not improvise)

```
{author}_{title}_{year}-xxx_{orientation}_{color}[_{nudity}].jpg → .webp
```

- Filenames must be **ASCII, lowercase, no spaces**. Two existing files break this
  (`..._not- nude.webp` with a space, `...die-tochter-des-gärtners...` with `ä`) and
  are currently broken in the image sitemap — see Task 3.
- Never build CDN URLs by hand; use `src/utils/imageResizingS3.ts`.

### Acceptance criteria

- [ ] Photographer page renders at `/photographers/{surname}` with intro, biography, timeline, gallery
- [ ] `Person` JSON-LD present; `generateMetadata` returns title/description/canonical/OG
- [ ] `/photographers/{surname}.md` returns the Markdown biography (rewrite in `next.config.ts`)
- [ ] All renditions w400→w1600 exist on the CDN (no gaps — run `scripts/restore-missing-large-renditions.mjs` to check)
- [ ] New URLs appear in `sitemap-0.xml` and images in `image-sitemap.xml` after build
- [ ] Homepage carousel and photographers grid show the new entry

### Open decisions

- [x] Target number for this round (e.g. +5 photographers)?
      **Decided 2026-11-08 (Carles): 3 — Eugène Atget, Gertrude Käsebier, Rudolf Koppitz.**
      Sources: `docs/research/2026-11-08-new-photographers-sources.md`.

### Round 1 progress (2026-11-08)

New pipeline (RUNBOOKS routine 1, rewritten): `0-fetch-from-commons.mjs` (Commons candidates →
`review.html` → `decisions.json` → `--apply`), `run-pipeline.mjs` (scripts 1–3 with `--folder/--author`),
`4-publish.mjs` (S3 sync → CDN check → Supabase; plan by default, `--yes` to write). Prompts in
`docs/prompts/2026-11-08/`. Commits `5a32917`, `50c6222` + timeline/llms/fetch-fix commit.
Low-res rule (Carles): long side ≥ 1600 px; 900–1600 only as a ticked exception, warn above 10 %.

- [x] **Koppitz** published 2026-11-08: photographers id 65, slug `koppitz`, 12 images
      (images_resize ids 2793–2804; 1 low-res exception: Hedy Pfundmayr), portrait = *Auf Skitour*
      (no face portrait of him on Commons; his self-portrait *In the Bosom of Nature* is a nude).
      Live check: page 200, own canonical, Person + ImageGallery + BreadcrumbList JSON-LD, `.md` route,
      listed on `/photographers`. Timeline (13 events) + `llms.txt` in the next deploy.
      **Deployed `3be7763`, verified live 2026-11-08:** timeline (13 events) on the page, `llms.txt` lists him,
      `sitemap-0` 29 URLs incl. `/photographers/koppitz`, `image-sitemap` 12 Koppitz entries (1,169 images),
      index lastmod 2026-11-08 14:00 UTC; IndexNow ran in postbuild (Bing). GSC: "URL is not on Google" →
      **indexing requested 2026-11-08** (Claude in Chrome, Carles's go). Re-inspect ~2026-11-15.
      **Re-inspected 2026-11-16** (GSC read live by Claude in Chrome, read-only): **"URL is on Google",
      page is indexed.** Last crawl 2026-11-08 11:06, Googlebot smartphone, fetch successful; sitemaps
      `image-sitemap.xml` + `sitemap.xml`; referring page: none detected; Breadcrumbs 1 valid item.
      Pages report same day: indexed **22** (was 21), not indexed 19 (noindex 3, redirect 3, 403 2, 404 1,
      Crawled – not indexed 5, Discovered – not indexed 5 with validation Passed). Nothing to request.
      Note: GSC access is on the **second** Google account in Chrome (`/u/1/`); the default account has none.
      Carles to check the mobile app shows Koppitz (same tables).
      Seen, not changed: "Quick Facts → Nationality" shows `origin` (a birthplace) for every photographer.
- [ ] **Atget** (Met 134 + Getty 60 hi-res on Commons; heavy dedupe) — **next session**: run
      `0-fetch-from-commons.mjs --folder eugene-atget --category "Photographs by Eugène Atget in the Metropolitan Museum of Art"
      --category "Photographs by Eugène Atget in the J. Paul Getty Museum"` (depth 0–1; the full category has 3,684 files).
      Known script gap: dedupe pre-selection misses variants with different titles (Koppitz had 6 Bewegungsstudie
      versions) — Carles dedupes by hand in the sheet.
- [ ] **Käsebier** (LoC + Met; rewrite period racial wording in LoC titles).
- Porting to mobile: nothing to code (same tables); Carles checks the app shows Koppitz.
- [x] Slug policy for non-ASCII surnames — `de-la-vaudère` is currently a raw
      non-ASCII URL. Decide: transliterate to `de-la-vaudere` + 301, or keep and
      percent-encode everywhere. **Blocks Task 3.**
      **Decided 2026-10-01: ASCII only** (Carles). Finding: the DB `slug` is
      already `de-la-vaudere` and the site links to it; only
      `scripts/generate-sitemap-0.ts` built the URL from `surname` instead of
      `slug`. Fix + 301 for the accented URL:
      `docs/prompts/2026-10-01/photographer-slug-ascii.md`. Follow-up (not
      scheduled): `PhotographersViewCard.tsx` links via `slugify(surname)`
      instead of the DB `slug`; works for the current 14, fragile for new names.

---

## Task 2 — Add more affiliate partners to the list

`[x]` **Goal:** expand the affiliate/toolkit catalogue and make the toolkit pages actually indexable.

**Shipped 2026-09-11** and verified in production. Write-up:
`affiliate-reports/AFFILIATE-PARTNERS-REPORT-2026-09-11.md` (decisions in
`AFFILIATE-PARTNERS-PLAN-...`, the run itself in `AFFILIATE-RUNBOOK-...`).

TASCHEN added across six Awin programmes behind `/api/go/taschen`; Amazon,
Poster Master and Big Wall Décor hidden via `is_active`; migrations 007-010.
Also fixed while in here: ~24 undisclosed links to the terminated Amazon
account on the homepage photographer cards (from the legacy
`photographers.store` column, never counted in the June cut from 88 to 12),
affiliate URLs leaking into Person `sameAs` structured data, an untracked
toolkit hero CTA, and `AWIN_PUBLISHER_ID` not reaching the SSR runtime on
Amplify.

**Remaining follow-ups are listed at the end of the report** — the big one is
Fine Art America on Awin 88153, where 18 existing links earn nothing because
that programme is still Pending Approval (applied; see Carried forward).

### Where the data lives

| Piece | Location |
|---|---|
| Advertisers | Supabase `affiliate_advertisers` (`name, slug, platform, logo_url, description, website_url, header_url, banner_image_url, promo_url, banner_link_url, promo_code, promo_code_url, editorial_note jsonb, template`) |
| Products | Supabase `affiliate_products` (`advertiser_id, type, title jsonb, description jsonb, affiliate_url, image_url, photographer_author, featured, sort_order`) |
| Types | `src/types/supabase.ts` |
| Fetchers | `src/utils/fetchAffiliateDataSSR.ts` — `getGeneralAffiliateResources`, `getAffiliateProductsByAuthor`, `getToolkitDataBySlug` |
| Page | `src/app/toolkit/[slug]/page.tsx` (+ `loading.tsx`, `not-found.tsx`) |
| Templates | `src/components/toolkit/templates/Template{Default,Software,Print,Marketplace}.tsx`, chosen by `advertiser.template` via `TEMPLATE_MAP` |
| Surfaces | Homepage `ResourcesSlider` (via `src/app/page.tsx` → `HomeClientWrapper`), photographer pages (via `getAffiliateProductsByAuthor`) |
| Legacy migration | `scripts/migrations/migrate-affiliate-links.ts` (moved `photographers.store` → affiliate tables) |

### Steps per partner

1. Insert the `affiliate_advertisers` row. `slug` becomes `/toolkit/{slug}`.
2. Set `template` to one of `software` / `print` / `marketplace`, or leave null for `TemplateDefault`.
3. Fill `editorial_note` as `{ "en": "..." }` — it is jsonb for future localization, not a plain string.
4. Insert `affiliate_products` rows; set `photographer_author` when a product belongs to one photographer (that is what puts it on the photographer page), leave null for general resources.
5. Use `featured` + `sort_order` to control placement in the templates.
6. Verify the disclosure badge renders (`ToolkitAffiliateBadge.tsx`) and that
   `src/app/legal/terms-of-service/page.tsx` still describes the programs accurately.

### Known gaps to fix as part of this task

- [x] **`/toolkit/[slug]` pages are not in any sitemap.** Fixed 2026-09-11:
      `scripts/generate-sitemap-0.ts` now queries `affiliate_advertisers` and emits a
      URL per *active* advertiser.
- [ ] Toolkit pages emit `CollectionPage` JSON-LD with **hardcoded `width: 800, height: 600`**
      for every product image (`src/app/toolkit/[slug]/page.tsx`). Use real dimensions, or
      consider `ItemList`/`Product` instead — the current markup asserts sizes that are wrong.
      2026-10-03 finding: not a live defect. The `CollectionPage` branch of
      `JsonLdSchema.tsx` only emits each item's `name`; width/height/encodingFormat
      are passed but never rendered. Dead props only, low priority.
- [x] Outbound affiliate links use `rel="sponsored"` alone in 12 places (toolkit card,
      `ShopLink`, all four templates, `ToolkitHero`). Add `noopener noreferrer` — only
      `PhotographerLinks.tsx` does it correctly today.
      Done 2026-09-11 in `ShopLink.tsx`, `TemplateDefault.tsx`, `ToolkitHero.tsx`
      and `inputs/dropDown` (which had never read `DropdownItem.affiliate` at all,
      the reason the homepage Amazon links were undisclosed).
      `TemplateSoftware/Print/Marketplace` done 2026-10-01 (openCode,
      `docs/prompts/2026-10-01/seo-hygiene-batch-1.md`).
- [x] Duplicate file to delete: `src/components/toolkit/ToolkitAffiliateBadge (1).tsx`. Deleted 2026-10-01.
- [x] `getGeneralAffiliateResources` has the `.is("photographer_author", null)` filter
      commented out, so photographer-specific products also appear in the homepage
      slider. **Decided 2026-09-11: filter back on.** The slider is a general
      resources shelf; per-photographer products belong on the photographer page.
      It also stops one partner with many per-photographer rows from crowding the
      12 slots, which matters after the June spam update.

### Acceptance criteria

- [ ] `/toolkit/{slug}` renders with the right template and 404s cleanly for unknown slugs
- [ ] New partner appears in the homepage `ResourcesSlider`
- [ ] Photographer-linked products appear on the matching `/photographers/{surname}` page
- [ ] Toolkit URLs present in `sitemap-0.xml` after build
- [ ] Affiliate disclosure visible on every surface that shows a paid link

### Open decisions

- [x] Which partners/networks to add (Awin? Amazon? print-on-demand? software)?
      **Answered 2026-09-11.** Three purposes, three partners: books **TASCHEN**
      (Awin, six regional programmes behind `/api/go/taschen`), prints **WhiteWall**
      (Awin) and **Fine Art America**, software **Retouch4me** (Awin). Amazon
      (terminated), Poster Master and Big Wall Décor hidden via `is_active = false`.
      Enjox Toys never linked — an adult-products link would reclassify the site.
      Nexbie and the 30 Awin invitations declined.
      Follow-up: Fine Art America turns out to be on Awin (advertiser **88153**,
      30-day cookie) and our 18 FAA links are untracked — apply, then rewrite them.
      No TASCHEN edition exists for Edward Weston, Anne Brigman, Robert Demachy or
      Julia Margaret Cameron; those pages stay prints-only.
- [ ] Do we want a `/toolkit` index page? Today there are only `[slug]` pages, so
      the section has no hub and no internal linking entry point.

### Carried forward from the 2026-09-11 ship

- [x] **Fine Art America on Awin 88153.** Applied, still Pending Approval
      (not rejected). The 18 FAA links earn nothing and FAA is hardcoded out
      of the homepage shelf. Approval turns into revenue with one SQL update.
      Largest item outstanding.
      2026-10-03: chased by email 11 Sep and via the Awin contact form 3 Oct.
      Decision (Carles): if there's no answer by **2026-10-17**, retire FAA from
      the live affiliate products (`is_active = false` on the advertiser and its
      18 products, never delete; RUNBOOKS routine 3 "Retire a partner").
      Mobile reads the same tables, so the retirement covers it too.
      **Retired 2026-10-19** (Carles). Awin dashboard still "Pending", no
      reply by email (only an FAA support auto-reply from Dec 2025). Supabase:
      advertiser `fine-art-america` (`b8998170-…`) + its 18 products set
      `is_active = false`, no rows deleted; verified `adv_active=false`,
      `products_active=0`. Mobile: effective immediately (same tables).
      Web: `/toolkit/fine-art-america` and its `sitemap-0` entry drop out on
      the next Amplify build (prerender + sitemap are build-time). After that
      deploy: check `/toolkit/fine-art-america` → 404 and absent from
      `sitemap-0.xml`. **Verified live 2026-10-19:** 404, 0 matches in
      sitemap-0. To revert if Awin approves later: same two updates with
      `true`, then rewrite the 18 links to Awin tracking links.
      Follow-up (not scheduled): the hardcoded "fine art america" exclusion in
      `src/components/sliders/ResourcesSlider.tsx` is now dead code.
- [x] **Soft 404 on `/toolkit/amazon`, `/toolkit/poster-master`,
      `/toolkit/big-wall-decor`.** `dynamicParams = false` is set and only the
      four active slugs are prerendered, but the middleware matcher makes the
      route dynamic, so `notFound()` fires after the 200 header is sent. Three
      previously-indexed URLs answer 200 with not-found content.
      2026-10-01: real cause was `toolkit/[slug]/loading.tsx` (streaming sends
      the 200 first); deleted. Local `yarn start`: all three + unknown slug → 404,
      `/toolkit/taschen` → 200. Verified on production 2026-10-01 (`56ddd34`):
      amazon / poster-master / big-wall-decor / unknown slug → 404, taschen → 200.
- [x] **Duplicate anchors in `toolkitCard.tsx`** — image and "Shop now" both
      link to the same URL, so the homepage shows 30 sponsored anchors for 18
      products.
      2026-10-03 (openCode, `docs/prompts/2026-10-03/toolkit-card-single-link.md`):
      image no longer a link, one sponsored anchor per card; GTM event
      `toolkitCardClicked` removed (clicks now only `toolkitShopNowClicked`);
      `"<name> affiliate"` dropped from toolkit `keywords`. lint + tsc clean.
      Shipped `c505bf7`, verified live 2026-10-03: server HTML of `/` has
      18 sponsored anchors (12 "Shop Now" + 6 photographer-card dropdown links),
      down from 30; no image inside a sponsored link; `/toolkit/taschen`
      keywords no longer contain "affiliate".
      New finding (not scheduled): after hydration the live DOM holds **two**
      `.home_container` blocks (each with `home_pageContent`, `aria-hidden`),
      so the browser shows 24 cards / 36 sponsored anchors. SSR has one.
      Find out why `HomeClientWrapper` content mounts twice on the client.
- [ ] **Drop `photographers.store`.** Dead in code, still populated.
- [ ] Ask the TASCHEN programme manager which programme is credited for NL, PT
      and AU orders, and what the commission rate is (not published).

---

## Task 3 — Recover from the 26 June 2026 traffic drop

`[~]` **Goal:** reverse the Google Web-search drop of 2026-06-26 (−83% impressions,
June 2026 spam update) and track recovery after the 2026-09-11 fixes.

> **Reframed 2026-10-01.** This task was opened as a "mid/late August" drop with
> the 12–13 Aug sitemap rewrite as prime suspect. GSC data (see **Findings**
> below) shows no August step change in Web, and Image search was never a real
> channel, so that hypothesis is ruled out. The section below is kept as the
> record of it; its defect list still stands, as hygiene, not as the cause.
> Cause write-up: `seo-reports/11-09-2026/MOSAIC-SEO-DROP-ANALYSIS-2026-09-11.md`.

### Former prime suspect: the 12–13 August sitemap rewrite (ruled out 2026-10-01)

Three commits landed on 12–13 August, immediately before the drop window:

| Commit | Date | What it did |
|---|---|---|
| `bb65846` | 2026-08-12 | sitemap generator rewrite, 301 redirects, page sitemap fix, restore script |
| `40f8ed3` | 2026-08-12 | w1600 restore for indexing; percent-encoding of image `<loc>` |
| `e6ffe07` | 2026-08-13 | further sitemap / image-sitemap fixes |

**`bb65846` replaced 990 of the 1010 `<image:loc>` entries.** Before that commit
`generate-image-sitemap.ts` advertised **every** image at `w1600`:

```diff
- const loc = `${image.base_url}/w1600/${filenameWebp}`;
+ const loc = `${image.base_url}/${bestSizeFolder(image.width)}/${filenameWebp}`;
```

The new `bestSizeFolder(image.width)` spreads them across buckets — the sitemap now
lists 573 w1600, 154 w800, 144 w1200, 85 w600, 46 w400 and 8 originalsWEBP. So **437
images changed URL**, i.e. Google is told the previously indexed w1600 URL is no longer
the canonical image for those. `40f8ed3` then wrapped every loc in `encodeURI(...)` with
`+` → `%2B`, changing a further set a second time the same day.

Note this also means those images are now offered to Google Images at **lower resolution**,
which hurts ranking independently of the URL churn.

Google indexes image results by URL. Changing ~all of them in one day, twice,
would drop image-search impressions and clicks with roughly this timing. That is the
leading hypothesis and it is testable in Search Console.

### Concrete defects found in the repo (fix regardless of cause)

- [x] **Sitemap lists images that do not exist.** (2026-10-01: all live image URLs return 200, see Findings.) `restore-missing-large-renditions.mjs`
      failed on 8 renditions ("no originalsWEBP source"), and two of them are still
      listed in `public/image-sitemap.xml`:
      - `holland-day/w1600/holland-day_woman-drapery-halo-staircase-seated_year-1890_vertical_female_bw_not-%20nude.webp` (filename contains a space)
      - `julia-margaret-cameron/w1200/julia-margaret-cameron_die-tochter-des-g%C3%A4rtners-...webp` (non-ASCII filename)
      → verify they 404 on the CDN, then either restore the renditions or drop them from the sitemap.
      Also check the matthew-brady failures (`ruins-of-strasburg`, `napoleon-sarony`) are genuinely absent from the sitemap.
- [x] **Raw non-ASCII page URL in the sitemap:** `https://www.mosaic.photography/photographers/de-la-vaudère`.
      Sitemap `<loc>` values must be URL-escaped. Ties to the slug decision in Task 1.
      Fixed 2026-10-01: `generate-sitemap-0.ts` uses `photographers.slug`; 308 from
      `/photographers/de-la-vaud%C3%A8re` (encoded `source` in `next.config.ts`; the raw
      form does not match). Verified live: sitemap-0 lists `de-la-vaudere`, redirect 308.
- [x] **Contributor slug changed without a redirect:** `/community/photography/elcarles`
      → `/community/photography/elcarles78` in `bb65846`. `next.config.ts` only redirects
      `/contributors` → `/community/photography`. Add a 301 for the old slug.
      2026-10-01: added in `next.config.ts` (permanent → 308); verified on
      production 2026-10-01: 308 → `/community/photography/elcarles78`.
- [x] **Stale sitemap index:** (2026-10-02: live index lastmod = deploy time 2026-10-02T15:44Z; `generate-sitemap-0.ts` regenerates it.) `public/sitemap.xml` `lastmod` is `2026-08-12T22:56:52Z`,
      but `image-sitemap.xml` was changed again on 08-13 (`e6ffe07`). The index does not
      signal the newer sitemap. Make `postbuild` regenerate the index too.
- [ ] **`next-sitemap.config.js` is orphaned.** It sets `generateRobotsTxt: true` and its
      own policies, but `postbuild` runs the three custom `tsx` generators and never
      `next-sitemap`. `public/robots.txt` is hand-maintained. Either wire it back in or
      delete the config so nobody edits the wrong file.
- [x] Sitemaps are **committed to `public/`** and also **regenerated at build**. Confirm
      a deploy cannot ship a stale committed copy.
      Confirmed 2026-10-01: committed `sitemap-0.xml` still had the accented URL, the
      live one after the Amplify build did not, so postbuild output wins.
      Note: postbuild fails locally on Node 20 (Supabase realtime needs native
      WebSocket); Amplify runs Node 22. Ties to the `.nvmrc` drift.

### Other things to rule out

- [ ] Analytics rather than traffic: `AnalyticsLoader.tsx` injects GTM
      (`GTM-N74Q9JC5`) on every page and Clarity (`ttu5c2if1l`) only on consent.
      Confirm the cookie banner / consent behaviour did not change around the drop —
      a consent change looks exactly like a traffic drop in GA4.
- [ ] CSP in `next.config.ts` — confirm no GA/GTM/Clarity host was dropped from
      `script-src` / `connect-src` / `img-src`.
- [ ] Seasonality (mid-August), a Google core update, or a Bing/Discover swing.
- [ ] Check `scripts/indexnow.ts` actually ran on the last deploys (IndexNow key + admin secret present).

### Investigation plan (in order)

1. **GSC — Performance:** compare 4 weeks before vs after 2026-08-12, split by
   **Search type = Image vs Web**. If the loss is concentrated in Image, the sitemap
   rewrite is confirmed as the cause.
2. **GSC — Pages / Indexing:** look for a spike in "Crawled – currently not indexed"
   or "Not found (404)" after 08-12, and check the image sitemap's submitted-vs-indexed count.
3. **GSC — Sitemaps:** confirm all four sitemaps parse, and check the reported
   discovered-URL counts against the repo (25 pages, 1010 images).
4. **GA4:** compare sessions by channel and landing page over the same window; confirm
   the drop shows in Search Console too (if only GA4 dropped → consent/tagging issue).
5. Spot-check 10 image URLs from `image-sitemap.xml` for HTTP 200, including the two suspect ones above.
6. Fix whatever the above proves, resubmit sitemaps, ping IndexNow, and re-check in 2–3 weeks.

### Findings

**2026-10-01 — first re-check after the 2026-09-11 fixes** (source:
`docs/seo-reports/mosaic.photography-Performance-on-Search-2026-09-28/`,
GSC Performance, Search type = **Web only**, data 2026-06-26 → 2026-09-25).

| Window | Days | Clicks/day | Impressions/day |
|---|---|---|---|
| 26 Jun – 23 Jul (right after the cliff) | 28 | 1.6 | 22.6 |
| 14 Aug – 10 Sep (after the 12–13 Aug sitemap rewrite, before the fixes) | 28 | 1.7 | 25.6 |
| 12 – 25 Sep (after the fixes) | 14 | 2.4 | 17.8 |

- **No mid-August step change in Web search.** Impressions/day are flat from
  late June through 10 Sep. The drop is the **26 Jun cliff** (~−83% impressions,
  149 → 25/day, position 5.6 → 23), attributed to the June 2026 spam update in
  `seo-reports/11-09-2026/MOSAIC-SEO-DROP-ANALYSIS-2026-09-11.md`. The
  "mid/late August" framing and the sitemap-rewrite hypothesis above still
  need checking for **Image** search only — this export doesn't contain it.
  Not rewriting the section until the Image split is in.
- **After the fixes:** clicks/day up (~+40%), impressions/day down (~−30%).
  Only 14 days, single-digit daily numbers — not a trend yet, no recovery yet.
- Homepage takes 156 of the clicks; top query "vintage nude photography"
  (43 clicks, 385 impr, pos 6.0). Four `/#section` fragment URLs show
  126 impressions each at pos 8.4 (sitelinks), 0 clicks.
- **Still missing for attribution:** same export with Search type = Image;
  Pages → Indexing export after 09-11; Sitemaps report (submitted vs
  indexed). Next re-check: scheduled task on 2026-10-02.

**2026-10-01 — image sitemap checked live, URL by URL.** All 1000 unique
`<image:loc>` URLs return 200, including the four suspects (space, `ä`, two
Brady files), so the "sitemap lists images that do not exist" defect is
resolved as far as Google sees it. Two new issues: 1010 entries but only 1000
unique (10 images listed twice: 7 von Plueschow, 1 Stieglitz, 1 Brady, the
Holland Day portrait), and `generate-image-sitemap.ts` has the same
surname-instead-of-slug bug as sitemap-0, so the live file still has
`/photographers/de-la-vaudère` with 38 images. Fix prompt:
`docs/prompts/2026-10-01/image-sitemap-slug-dedupe.md`. **Shipped and verified
live 2026-10-01:** image-sitemap lists `/photographers/de-la-vaudere`, 1010 images. Correction (same day): the 10 "duplicates" are the
homepage's 10 featured images, listed once under `/` and once under their
photographer page. That is valid (Google allows one image on several pages),
not a defect. The fix keeps both listings and only dedupes within the
photographer blocks, as a guard. Also noticed: `collection-sitemap.xml` lists
`/profile/collections/<uuid>` URLs; confirm those pages are public and meant
to be indexed.

**2026-10-01 — Image vs Web split, 6 months** (sources:
`docs/seo-reports/…-2026-10-01-IMAGE/`, `…-2026-10-01-WEB-6M/`,
`…Coverage-2026-10-01/`). GSC's Web filter now has sub-options
Text-based / Multimodal; picking Web exports Text-based, and its daily
numbers match the 09-28 Web export exactly (92 overlapping days, 0 diffs).

| Window | Web clicks/day | Web impr/day | Image impr/day |
|---|---|---|---|
| 1 Apr – 11 Jun | 5.6 | 92.9 | 6.2 |
| 12 – 25 Jun (peak) | 11.9 | 136.0 | 3.1 |
| 26 Jun – 23 Jul | 1.6 | 22.6 | 1.8 |
| 15 Jul – 11 Aug | 1.5 | 17.9 | 2.3 |
| 12 Aug – 10 Sep | 1.6 | 25.1 | 1.3 |
| 12 – 30 Sep | 2.4 | 17.9 | 0.8 |

- **The sitemap-rewrite hypothesis is ruled out as a cause of lost traffic.**
  Image search was never a real channel: ~6 impressions/day at best,
  0–2 clicks per week in 6 months. Image impressions did fall further
  after 12 Aug (2.3 → 1.3/day), but from a base too small to matter.
  The defects listed above (missing renditions, unescaped `<loc>`,
  stale index lastmod) are still worth fixing, as hygiene, not recovery.
- **Attribution:** the loss is the Web cliff on 2026-06-26 (136 → 23
  impressions/day, −83%), matching the June 2026 spam update analysis.
  Clicks/day since the 09-11 fixes are 2.4 vs 1.6 before; impressions
  have not recovered.
- **Indexing, 09-03 → 09-20:** indexed 14 → 16, not indexed 33 → 33.
  Crawled–currently not indexed 13 → 10 (validation **Failed**),
  Discovered–currently not indexed 13 → 15 (validation Started),
  noindex 2 → 3, redirect 3, 403 2. Which URLs failed validation is not
  in the export (needs the drilldown table per reason).
- **Sitemaps report (read 21–28 Sep):** all four "Success". Discovered:
  `sitemap.xml` index 54 = `sitemap-0` 29 + `collection-sitemap` 10 +
  `image-sitemap` 15, identical to the `<loc>` counts in `public/`. Index
  last read 09-28, so Google has the post-09-11 sitemaps.

**2026-10-02 — scheduled re-check** (source: `docs/seo-reports/2026-10-02/`,
GSC compare exports Web + Image, Coverage, two drilldown tables; Sitemaps
screenshot). Per day:

| Comparison (Web) | Clicks/day | Impr/day |
|---|---|---|
| 29 May–25 Jun → 26 Jun–23 Jul | 12.5 → 1.6 | 136 → 22.6 |
| 15 Jul–11 Aug → 12 Aug–8 Sep | 1.5 → 1.6 | 17.9 → 26.0 |
| 24 Aug–11 Sep → 12–30 Sep (post-fix, 19 d each) | 1.9 → 2.2 | 24.2 → 16.7 |

- Image impressions 214 → 50 → 37 → 15 across the same windows, 2 clicks total. Confirms 2026-10-01 conclusion.
- Post-fix impression dip is mostly the 4 `/#section` sitelinks disappearing
  (96 → 0); without them 363 → 318 (−12%). Homepage position 32.0 → 21.6,
  CTR 8.2% → 12.9%. "vintage nude photography" 5 → 12 clicks, pos 5.9. Not a recovery yet.
- Coverage data still ends 09-20: indexed 16, not indexed 33 (unchanged).
- Crawled–not indexed (validation Failed, 10): photographers **cameron,
  weston, von-gloeden, hudson-white**, 3 legal pages, 2 CDN fonts,
  `site.webmanifest`. Last crawled May–5 Aug, i.e. never seen post-fix.
- Discovered–not indexed (validation Started, 15, never crawled):
  **demachy**, `toolkit/taschen`, 3 community pages, old `de-la-vaudère`
  URL (now 308), 9 `/profile/collections/<uuid>`.
- Sitemaps: unchanged, all 4 Success, 54 = 29 + 15 + 10; sitemap-0 read 10-01.
- [x] Indexing requested via URL Inspection for cameron, weston,
  von-gloeden, hudson-white, demachy (Carles, 2026-10-02).
- **Decision (Carles, 2026-10-02):** user collections don't need indexing.
  They were already `noindex` (`profile/collections/[id]/layout.tsx`) but
  listed in `collection-sitemap.xml`, a mixed signal. → keep `noindex`
  (switch to `follow`), drop `collection-sitemap` everywhere.
  Prompt: `docs/prompts/2026-10-02/drop-collection-sitemap.md`.
  After deploy: remove `collection-sitemap.xml` in GSC → Sitemaps.
  Porting to mobile: n/a (web sitemap only).
- Note on the "Stale sitemap index" defect: `generate-sitemap-0.ts` (l. 176–180)
  already regenerates `sitemap.xml` at postbuild; only the committed
  `public/` copy is stale. Verify live `lastmod` after the next deploy, then tick it.
- [x] `docs/features/seo.md` sitemap table updated by the prompt above (openCode, 2026-10-02; tsc + lint clean).
- **llms.txt is not live** (Carles, 2026-10-02: /llms.txt → 404). The file sits
  in the repo root, not `public/`, since at least 2026-06-04. Breaks the GEO
  rule in CLAUDE.md. Prompt: `docs/prompts/2026-10-02/serve-llms-txt.md`.
  Done locally 2026-10-02 (openCode): `git mv` to `public/llms.txt`, dev
  server returns 200 text/plain; middleware can't gate it (`.` early return).
  Content fixed: `/community` → `/community/photography` (+ `[slug]` path),
  Käsebier removed (no page), 7 missing photographers added (list = the 14
  in sitemap-0). Deployed 2026-10-02 (`fe998d7` failed build: commit missed
  package.json; fixed by `9c34433`, green). Live: /llms.txt 200 but shown as
  mojibake (no charset from Amplify). Fix prompt:
  `docs/prompts/2026-10-02/llms-txt-charset.md` (openCode 2026-10-02: header
  added in `next.config.ts`, dev returns `charset=utf-8`). [x] Live "—" renders
  (2026-10-02). The `next.config.ts` header has **no effect on Amplify**: files in
  `public/` are served by CloudFront and never reach Next, so live was still
  `text/plain`. Fixed in Amplify console → Hosting → Custom headers and cache
  (pattern `/llms.txt`, `Content-Type: text/plain; charset=utf-8`, kept the two
  `.well-known` JSON entries) + redeploy. Verified: llms.txt `charset=utf-8`,
  assetlinks.json still `application/json`. Rule: headers for `public/` files go
  in the Amplify console (no `customHttp.yml` in the repo), not `next.config.ts`.
  Live sitemap.xml lists only sitemap-0 + image-sitemap. GSC:
  `collection-sitemap.xml` removed (Carles, 2026-10-02).
  Open (low): prose names "Jean-Louis-Marie-Eugène Durieu" / "Clarence
  White" vs slugs `eugene-durieu` / `clarence-hudson-white`; kept as is.
  Leftover `collection-sitemap` refs (llms.txt, next-sitemap.config.js,
  docs/architecture.md) cleaned in an openCode follow-up the same day.
- Next re-check: ~2026-10-16 (2 weeks after indexing requests).

**2026-10-20 — re-check after indexing requests** (read live in GSC + GA4 by
Claude in Chrome; no CSV exports saved). Windows: post-fix **12 Sep–18 Oct**
vs pre-fix **6 Aug–11 Sep**, 37 days each.

GSC, Search type = Web (Google only):

| | Clicks | Impr | CTR | Pos |
|---|---|---|---|---|
| 6 Aug–11 Sep | 62 (1.7/d) | 884 (23.9/d) | 7.0% | 35.5 |
| 12 Sep–18 Oct | 68 (1.8/d) | 650 (17.6/d) | 10.5% | 31.6 |

- Homepage 66 of 68 clicks; impressions 864 → 604 (sitelinks gone, as on 10-02).
  Photographer pages start to show: brady 0 → 28 impr, hudson-white 4,
  stieglitz 4, cameron 3, demachy 3 (+1 click). "vintage nude photography"
  15 clicks / 143 impr (flat).
- **Indexing (data to 11 Oct): indexed 16, not indexed 33 → 23.** All 5 pages
  requested on 10-02 (cameron, weston, von-gloeden, hudson-white, demachy) are
  **indexed**, crawled 2 Oct. 11 of 14 photographer pages indexed.
  Indexed list also has home, about, faq, app and `toolkit/fine-art-america`
  (retired 10-19, should drop out).
- Crawled – currently not indexed (11, validation Failed): photographers
  **holland-day, von-bucovich** (crawled 11 Sep), **brigman** (22 Aug);
  `toolkit/retouch4me`, `toolkit/white-wall-de` (6 Sep); 3 legal pages,
  2 CDN fonts, `site.webmanifest` (May–Jun, harmless).
- Discovered – not indexed (15 → 4): `community/photography`,
  `/akiuonsen`, `/elcarles78`, `toolkit/taschen`. Collections gone (noindex + sitemap dropped).
- Sitemaps: all Success. index read 10-19 (43), sitemap-0 read 10-20 (28,
  was 29: FAA dropped), image-sitemap read 10-14 (15).

GA4, Traffic acquisition, session source / medium (sessions):

| Source | 6 Aug–11 Sep | 12 Sep–18 Oct | Δ |
|---|---|---|---|
| bing / organic | 955 | 656 | −31% |
| duckduckgo / organic | 411 | 269 | −35% |
| yahoo / organic | 316 | 176 | −44% |
| chatgpt.com / ai-assistant | 144 | 97 | −33% |
| google / organic | 51 | 43 | −16% |
| (direct) / (none) | 361 | 324 | −10% |
| **Total** | **2,512** | **1,791** | **−29%** |

- **New finding: Google is ~2% of sessions. The real organic channel is the
  Bing index** (Bing + DuckDuckGo + Yahoo ≈ 1,100–1,700 sessions per 37 days,
  and ChatGPT search also runs on Bing). Google recovery work alone can't move
  the total much.
- **The whole Bing family fell ~35% after 11 Sep, Google didn't.** Same day as
  `efb9cec` (UA age-gate bypass removed; crawlers now get the SSR page with the
  age-gate dialog on top). Hypothesis, not proven: Bing treats the dialog as
  an interstitial, or re-evaluated the pages. Other candidates: seasonality
  (Aug → Sep/Oct), a Bing update. The bypass must stay removed (cloaking).
  → Needs Bing Webmaster Tools data (Search Performance daily, start date of
  the drop; Site Explorer / URL Inspection on `/` to see what Bingbot renders).
- GA4 engagement unchanged (62% engaged, ~1m15s) → real traffic loss, not tagging.
- Next Google re-check: ~2026-11-03 (holland-day, von-bucovich, brigman).
  **Done 2026-11-03** (GSC read live by Claude in Chrome): **all 3 indexed**
  ("URL is on Google", Googlebot smartphone, canonical = inspected URL); last
  crawl holland-day 10-23, von-bucovich 10-25, brigman 10-25 (in 4 sitemaps).
  Pages report (updated 10-27): **indexed 21** (was 16), not indexed 19.
  Crawled – not indexed is down to 6, all harmless (2 CDN fonts, 3 legal pages,
  `site.webmanifest`; last crawled May–Jun). 403 (2): `cdn.` root and
  `cdn…/community/photography/akiuonsen` (Jun, harmless). noindex 3, redirect 3,
  404 1 — rows not opened. Discovered – not indexed 4: validation Passed.
  Nothing left to request; next Google look with the monthly sitemap check.
  **Bing, same day** (BWT URL Inspection API, all 29 URLs of `sitemap-0.xml`):
  **24 indexed**, incl. all 14 photographer pages (crawled 18 Oct–3 Nov),
  home, faq, app, community hub + both contributors, the 3 toolkit pages,
  privacy policy. **5 "Discovered but not selected"** (never crawled):
  `/photographers` (hub, new 10-21), `/about`, `/photo-curations`,
  `/legal/terms-of-service`, `/legal/credits`. `/photographers` and `/about`
  return 200 to bingbot with self-canonical, no noindex.
  **Bug:** `/photo-curations` is `noindex, nofollow` but listed in `sitemap-0.xml`
  (sitemap should only list indexable URLs). BWT sitemaps: 4 known, 0 errors;
  `collection-sitemap.xml` (removed 10-02) still listed, last crawl 5/22.
  - [x] BWT "Request indexing" for `/photographers` + `/about` — done 2026-11-03
        (Claude in Chrome, Carles's go). Re-inspect ~2026-11-10.
        **Re-inspected 2026-11-10** (Claude in Chrome): both still "Discovered but not crawled"
        in the Bing index; Live URL test passes for both ("URL can be indexed by Bing", no SEO/GEO
        issues, 2 markup types). Not re-requested. Next look with the 11-17 BWT reading.
  - **2026-11-10 — BWT "Crawl politeness issues" email: false alarm.** The sentence ("current crawl
    setting … preventing Bing from crawling effectively") is the hidden preview text of every BWT
    email since at least June (it says "www.website.com", and also appears on the permission-change
    mails for weddweb/rio-frances); the email body is only the monthly report. Checked: BWT Crawl
    Control = default, Recommendations empty, no crawl notification; bingbot UA gets 200 on `/`,
    `/photographers/koppitz`, `robots.txt` (Bingbot group has no Crawl-delay). Nothing to change.
    Same email, Bing October: **8.1K impressions (−25.3%), 742 clicks (−38.2%)** vs September.
  - [x] Drop `/photo-curations` (login-only, noindex is right) from
        `sitemap-0.xml`, `llms.txt` and both IndexNow lists (`scripts/indexnow.ts`,
        `src/app/api/indexnow/route.ts`) — done 2026-11-03 by openCode, prompt
        `docs/prompts/2026-11-03/drop-photo-curations-from-sitemap.md`. Lint OK,
        sitemap-0 = 28 URLs. Commit `a247012`; **verified live 2026-11-03**
        (build 15:01 UTC): `sitemap-0.xml` 28 `<loc>`, 0 `photo-curations` in
        sitemap-0 and `llms.txt`. Mobile: nothing to port.
  - [x] Optional: remove `collection-sitemap.xml` from BWT Sitemaps. Done 2026-11-07
        (Claude in Chrome, Carles's go): BWT now 3 sitemaps, 0 errors, 88 URLs discovered.
  - **Queued 2026-11-06 (not started):** now, no homepage change: BWT sitemap
    removal above; `/community/photography` duplicate paragraph + wrong Twitter
    description (openCode prompt); backlinks via rio-outreach-hub `find-prospects`.
    After the 11-17 BWT reading only: homepage payload (repeated `base_url`,
    `description` lazily for the lightbox) and #14 (`headers()` makes every
    route dynamic, TTFB ~1 s).
  - **2026-11-07:** BWT sitemap removal done (see above). `/community/photography` fix
    done locally by openCode (`docs/prompts/2026-11-07/community-page-meta-jsonld.md` +
    follow-up `community-og-image-size.md`): duplicate "Unlike the public domain archive"
    paragraph removed from the header; hub + contributor pages get their own `twitter`
    block and `og:image` (the page `openGraph` replaced the layout's, so there was none);
    contributor description no longer says "public domain works"; **new finding: neither
    page had JSON-LD (rule 8)** → hub `CollectionPage` + `ItemList` + `BreadcrumbList`,
    contributor `ProfilePage`/`Person` + `BreadcrumbList`. Contributor `og:image` = w1200
    with real width/height. lint/tsc clean; dev curls checked. Shipped `edd8a9c`,
    **verified live 2026-11-07:** hub paragraph ×1, twitter + og:image (og-image.jpg
    1200×630), CollectionPage/ItemList/BreadcrumbList; both contributor pages: no "public
    domain works", w1200 og:image with real size, ProfilePage/Person/BreadcrumbList; all
    JSON-LD blocks parse (4 per page). IndexNow for the 3 URLs: Carles, Git Bash → 200.
    ~~**Next session ("weiter"):** backlinks via rio-outreach-hub `find-prospects` (last of the 11-06 queue).~~
    **2026-11-08:** not run from here. Backlinks are owned by **rio-outreach-hub** (weekly scheduled
    round Mon 10:47 Santiago + daily reply check); status lives only in its `tracker/mosaic.csv` and
    `tracker/links.csv` (sync rule in the hub's `AGENTS.md`, 2026-11-08). State read 2026-11-08:
    13 rows, 10 sent (5 followed up, 5 with follow-up due 11-17), 0 replies, 0 links; **3 drafts in
    `review` since 11-02 wait for Carles** (library.ccsf.edu 74, francescasciandra.art 68, check her
    country first (ES/DE/IT rule), philamuseum.libguides.com 66).
    Same day (Carles, Git Bash, `outreach.py`): **approved** library.ccsf.edu + philamuseum.libguides.com
    (sent by the hub's hourly sender from Mon 11-09 08:00 UTC; ccsf is `ready_manual`, check
    `logs/activity.csv` if it doesn't go out); **rejected** francescasciandra.art (about page: likely
    based in Portugal, individual → no cold email without consent). 0 Mosaic drafts left in review.
    Note: `scripts/indexnow.ts` (postbuild) never sends community URLs; not changed.
    Seen, not changed (Carles decides): `akiuonsen` og:image is its featured nude photo,
    so share previews on social networks show a nude.
    Porting to mobile: n/a (web metadata only).

**2026-10-20 — Bing Webmaster Tools** (read live by Claude in Chrome; daily
series from the BWT Search Performance API, 12 months).

Weekly averages, Bing web (clicks/day · impr/day · avg pos):

| Week of | Clk/d | Impr/d | Pos |
|---|---|---|---|
| Dec 2025 peak (08–21 Dec) | ~111 | ~1,120 | 5.7 |
| Apr 2026 | 60–75 | ~660 | 7.4 |
| 25 May – 5 Jul | 30–44 | 320–460 | 6.2–8.6 |
| 13 – 26 Jul (spike) | ~73 | ~680 | 6.0 |
| 3 Aug – 13 Sep | 36–51 | 320–440 | 6.8–7.4 |
| 14 – 27 Sep | 36–46 | 327–419 | 6.9–7.3 |
| 28 Sep – 11 Oct | 29–36 | 321–339 | **8.9–12.0** |
| 12 – 18 Oct | **19.7** | **222** | 9.8 |

- **Correction to the GA4 note above: Bing shows no step on 11 Sep.** The
  two weeks after `efb9cec` look like August. The decline is long
  (Dec 2025 → now, ~−80% clicks) and has two recent steps: **position slips
  from ~7 to 9–12 from 1 Oct**, and **impressions halve overnight on 16 Oct**
  (~300/day → 137, 128, 104 on 16–18 Oct). No deploy on 16 Oct (last code
  deploy 10-03, docs-only/FAA build 10-19). Could be a Bing update; 3 days
  is too few to say.
- Last 7 d vs previous 7 d by page: homepage 2.2K → 879 impressions,
  196 → 98 clicks. Photographer pages are tiny on Bing (von-gloeden 71 → 17
  impr, the rest single digits). The loss is the homepage.
- URL Inspection `/`: **Indexed successfully.** Live test passed (13:13).
  Bingbot's rendered HTML has the H1, 83 `<img>`, the photographer names and
  the age-gate dialog (`aria-modal`) on top. Content is not hidden from Bing,
  so the age gate is not an indexing blocker; whether Bing scores it as an
  interstitial is unknown.
- BWT flags on `/`: **Error: meta description too long or too short.** Live
  description is ~205 characters; Bing wants roughly 25–160.
  **Notice: HTML size too long.**
- **Homepage HTML is 1.21 MB** (curl, same for bingbot and browser UA, 200,
  TTFB ~0.9–1.3 s). Of that, **946 KB is the RSC payload (`self.__next_f`)**:
  ~1,000 full `images_resize` rows (filename, base_url, description, width,
  height, nudity, … ×~1,000) serialized for the client. Visible HTML is ~250 KB.
  Likely since `25667e9` (2026-09-11, "server-render the site again"). Worth
  trimming regardless of the Bing question (page weight, crawl budget, CWV).
- **Correction (2026-10-20, from rio-social-hub `docs/STATE.md` + `GOTCHAS.md`):**
  the TLS outage was **2026-09-19 → 2026-09-25**, not mid-October. Amplify-managed
  cert (ACM us-east-1) expired 09-19; auto-renew failed because the DNS
  validation CNAME was missing and leftover Route 53 zones confused Amplify.
  Fixed 09-25: Route 53 zones deleted, custom domain re-added (manual config),
  Namecheap ALIAS @ + CNAME www → CloudFront `d1xf7vld6rsksa.cloudfront.net`;
  keep all `_…acm-validations` CNAMEs. Live cert 2026-09-25 → 2027-04-11 matches.
  Consequences:
  - **The 16 Oct Bing impressions drop is still unexplained** (no cert change
    since 09-25). Re-check BWT ~2026-10-27; if it persists, look for a Bing
    update or a site change around 15–16 Oct.
    **Re-check 2026-11-03** (BWT read live by Claude in Chrome, data to 1 Nov):
    the drop is **partly recovered, not gone.** Daily avg per week (impr / clicks / pos):
    5 Oct 339 / 29.0 / 12.0 · 12 Oct 222 / 19.7 / 10.0 · 19 Oct 198 / 19.7 / 9.3 ·
    26 Oct 263 / 20.7 / 7.5. 31 Oct + 1 Nov: 336/34 and 333/33 (pre-drop level,
    weekend). Homepage per day: 290 impr (1–14 Oct) → 108 (16–22) → 159 (25 Oct–1 Nov).
    Position recovered (12 → ~7.5); impressions ~80 % and clicks ~65 % of early Oct.
    Query mix changed: "nudes" 125 impr at pos 13.4 (1–14 Oct) → 56 at pos 4.7
    (25 Oct–1 Nov); von Gloeden/Plüschow "naked"-type queries and an
    "old young" query that brought impressions before 16 Oct are gone from the top list.
    Reading: fewer, better-matched queries (possibly Bing filtering some query
    classes), not a site penalty. Recovery starts ~21–24 Oct, after the homepage
    payload/meta fix (`923cc48`, 10-20) and `exclude_from_index` (10-24); can't
    separate the two. Still no confirmed Bing update for October (web check 11-03).
    Next: re-check BWT ~2026-11-17 (2 more weeks); if weekly avg stays ≥ 260 impr,
    close this item.
  - **The 12 Sep–18 Oct comparison windows above (GSC + GA4) contain the
    7 outage days.** Part of the GA4 −29% is downtime, not ranking loss.
    Next re-check: compare 26 Sep–onwards windows only, and read GA4 daily
    sessions 19–25 Sep to confirm the outage in the data.
  - Bing daily data shows normal impressions 20–25 Sep (served from its
    index while the site was down).
  - **Search updates (web check 2026-10-20):** Google **June 2026 spam update**
    ran 24 Jun ~12:00 ET → 26 Jun ~14:00 ET (SERoundtable), matching the
    26 Jun cliff. Google **September 2026 spam update** started 24 Sep
    09:15 PT, still rolling out 6 Oct (Coalition Technologies) → overlaps
    the outage and the post-fix window; read Google numbers from ~10 Oct on.
    No public Bing ranking update found for mid-October.
  - Before Apr 2027: confirm ACM shows the cert "eligible for renewal"; add an
    SSL-expiry monitor (backlog → IDEAS, Carles decides).
- [x] Homepage payload + meta description (shipped `4880ef5`, see Task 4 #13): prompt
  `docs/prompts/2026-10-20/homepage-payload-and-meta.md` (2026-10-20).
  Porting to mobile: n/a (web homepage only).
- **AI share-of-voice baseline (2026-10-20, from rio-social-hub;** full file
  `rio-social-hub/docs/metrics/2026-10-geo-baseline-soss-mosaic.md`). ChatGPT +
  Perplexity, logged out, 3 fresh chats per query, English. Mosaic in **6 of 24**
  answers, all from one query:
  - M3 "iPhone app with public domain vintage photographs from the 1800s and
    early 1900s?" → Mosaic #1 in 6/6. Cited source = **App Store listing**, never
    the website. Perplexity once: "designed for iPad, so iPhone availability may
    be limited".
  - M1 "public domain photographs by early photographers like Julia Margaret
    Cameron, organized by photographer?" → 0/6 (PD Image Archive, Met Open
    Access, V&A, Wikimedia Commons, LoC, Getty).
  - M2 "free website or app to explore pictorialist photography 1890–1930?" →
    0/6 (Met, George Eastman Museum, LoC, MoMA, Art Institute of Chicago).
  - M4 "Mathew Brady's portraits online with a short biography?" → 0/6
    (Smithsonian NPG, LoC, NPS).
  - Key finding: **mosaic.photography was never cited**, not even for
    photographer-page questions it answers. (Canonical bug #5, fixed
    2026-10-20, likely a factor.)
  - **Next session (Carles's order, one step at a time):** (1) verify in code
    how photographer pages are built today: URL, title/H1, intro, JSON-LD,
    internal links, App Store link; (2) check App Store listing iPhone vs iPad
    wording (where in App Store Connect); (3) propose smallest changes so
    photographer pages answer M1/M4 literally: question-style heading, short
    factual answer first, life dates, gallery, Person + ImageGallery JSON-LD,
    website ↔ App Store links; non-nude and ≤1930 rules stay; (4) then a task
    file for the code changes.
  - **Re-check the 4 queries: 2026-11-27 (day 60).**
  - **2026-10-21 — steps 1–4 done.**
    Step 1 findings (live brady/cameron + code): name spelled "Matthew" (historical
    and Wikipedia: Mathew); meta description template said "vintage nude
    photography" on all 14 pages (Brady: 0 nude of 79); `intro_md` (the short
    answer) only used by the `.md` route, never on the HTML page; Person JSON-LD
    `description` = ~2,000 chars raw Markdown incl. the "AI-Search & GEO Context"
    block; breadcrumb pointed to `/photographers` = 404, no hub; no links between
    photographer pages. (Claimed timeline `<h1>`s were wrong: react-chrono ignores
    `semanticTags.title`.)
    Decisions (Carles): A) `photographers.name` id 63 `Matthew` → `Mathew`
    (done in Supabase, 1 row; `author` stays `Matthew Brady` because it is the
    join key for images_resize + affiliate_products, so image captions still say
    "Matthew"); B) middle positioning: site-wide "Public-domain vintage
    photography, 1840s–1930s: fine-art nudes, portraits and documentary work by
    pioneering photographers."; photographer pages say "nude" only when
    nudeCount > 0; homepage title/H1 unchanged (Bing); C) build `/photographers`
    hub; D) keep the TASCHEN "1000 Nudes" book on all pages.
    Shipped (openCode, `docs/prompts/2026-10-21/photographer-pages-geo.md`):
    "Who was X?" + intro first; title `Name (yyyy–yyyy): Public Domain
    Photographs | Mosaic`; data-driven description; Person description ≤300
    chars plain text, dates YYYY-MM-DD; "More photographers" links; new
    `/photographers` hub (CollectionPage + ItemList, BreadcrumbList, in
    sitemap-0); new site description in layout. **Verified live 2026-10-21:**
    hub 200, canonical, 14 ListItems, in sitemap-0; brady title 60 chars, no
    "nude"; durieu "including fine-art nude studies"; Person desc 251/163 chars,
    no GEO block. IndexNow (Carles, Git Bash): `/`, `/photographers` + 14
    photographer URLs → 200.
    Follow-ups (not scheduled, Carles decides):
    - [x] (done 2026-10-21, second batch) Hub is only reachable via "All photographers" at the bottom of each
      photographer page: add a "Photographers" link in `ClientLayout`
      footer/menu (rule 9) and "See all photographers →" under the homepage cards.
    - [x] (done 2026-10-21, second batch) `scripts/indexnow.ts` (runs in postbuild): builds photographer URLs from
      `surname` (sends the accented Vaudère URL), sends toolkit URLs for
      inactive advertisers (404s), lacks `/photographers`. Same fix as the
      sitemap: use `slug`, filter `is_active`, add the hub.
      The IndexNow API is blocked from Claude's shells; submit from Git Bash.
    - Count mismatch: hub excludes the `000_aaa` portrait (Brady 78), detail
      page includes it (79).
    - Captions still "Matthew Brady" (`author` key in 3 tables + mobile).
    - Homepage `openGraph` in `page.tsx` overrides the layout's and has no image.
    - Biography `##` headings render as `<h2>`.
    Step 2 (App Store, 2026-10-21): listing is correct (platforms "iPhone,
    iPad"; compatibility iPhone/iPad/iPod/Mac M1+/Vision). Perplexity's "designed
    for iPad" comes from Apple's automatic label **"Designed for iPad. Not
    verified for macOS."**, shown because the app is offered on Apple Silicon
    Macs. Nothing we publish says "iPhone": the web `/app` page has 0 mentions
    of iPhone/iPad/Android; description + keywords none either.
    Done: App Store Connect → 1.4.0 → Werbetexte → Bearbeiten (no review) changed
    from "Introducing Community — discover contemporary photographers, explore
    curated galleries, and share your work. Now live in Mosaic!" to "Free on
    iPhone and iPad (and Android): 1,000+ restored public-domain photographs
    from 1840–1930, with photographer biographies and high-res downloads."
    Decided (Carles): keep Mac availability on (Preise und Verfügbarkeit →
    Apple Silicon Mac); revisit if the 2026-11-27 re-check still says "iPad only".
    Follow-up: next app version → add "iPhone and iPad" to Beschreibung (needs a
    new version).
    **2026-10-21 second batch** (openCode,
    `docs/prompts/2026-10-21/hub-links-app-page-indexnow.md`): footer link
    "Photographers" (first in the legal row, every page) + "See all photographers →"
    under the homepage cards; `/app` says "Free for iPhone, iPad and Android.",
    meta ends "Free on iPhone, iPad & Android.", new `MobileApplication` JSON-LD
    (iOS, iPadOS, Android; free; both store URLs; no rating); `scripts/indexnow.ts`
    now uses `slug`, only active advertisers, adds `/photographers` + `/app`
    (26 URLs, replayed offline). lint/tsc/tests clean. Side effect: `.sectionIntro`
    added to `home.module.css` also gives the toolkit intro paragraph a 2rem
    bottom margin (it was unstyled). Shipped `7db6ec5`. **Verified live
    2026-10-21:** `/` has 2 `href="/photographers"` + "See all photographers";
    footer link on photographer pages; `/app` platform line, meta "Free on iPhone,
    iPad & Android.", `MobileApplication` JSON-LD parses with both store URLs.
    ~~**Next session:** request indexing in GSC for von-plueschow, de-la-vaudere,
    moulin + `/photographers` (quota resets ~daily).~~ **Done 2026-10-21 17:30**
    (Carles): all 4 "Indexierung beantragt". The 3 photographer pages were already
    known to Google; `/photographers` = "URL is unknown to Google" (no referring
    sitemap, no referring page detected yet; the hub is a few hours old).
    Re-inspect the hub ~2026-10-28.
    Same day 17:40: `sitemap.xml` resubmitted in GSC → "Sitemap submitted
    successfully". Before it, `sitemap-0.xml` was last read 2026-10-20 (28
    discovered pages, i.e. before the hub existed); image-sitemap 15, index 43.
  Porting to mobile: App Store listing wording (step 2); app → website link.

### Acceptance criteria

- [x] The drop is attributed to a named cause with GSC/GA4 evidence, written up in this file (2026-10-01: 26 Jun spam update, GSC only; GA4 not checked)
- [ ] Web impressions/day back above the pre-cliff 1 Apr – 11 Jun baseline (~93/day)
- [x] Every URL in `image-sitemap.xml` returns 200 (2026-10-01: all 1000 unique URLs checked live, all 200)
- [x] No raw non-ASCII or unescaped characters in any sitemap `<loc>` (2026-10-01: sitemap-0 and image-sitemap both use `photographers.slug`; image locs are percent-encoded)
- [x] Old contributor slug 301s to the new one (308, 2026-10-01)
- [x] Sitemap index `lastmod` regenerates with its children (2026-10-02, verified live)

### Data we still need (not in the repo)

- Search Console access for `mosaic.photography` (Image vs Web split)
- GA4 property data for the same window
- Exact drop start date and magnitude

- **2026-12-31:** Carles: Google should bring far more visitors; research queued as **t13** in `docs/NEXT-SESSION.md` (read-only, web only), next session.

---

## Task 4 — Fix findings from the Ponytail code audit (2026-10-20)

`[~]` **Goal:** fix the security, privacy and SEO defects found by the external
code audit (Ponytail, VS Code, 2026-10-20). Claims were checked against the
code and the live site by Claude the same day; verdicts below.

### Batch 1 — do now (prompt `docs/prompts/2026-10-20/audit-batch-1.md`)

- [x] **#5 Canonical → homepage.** Live: `/photographers/*` and `/legal/*`
      output `canonical = https://www.mosaic.photography`. Cause: `alternatives:`
      typo in `photographers/[surname]/page.tsx` (since `eb20bfc`, 2026-05-21)
      plus a site-wide canonical in the root layout that every page without its
      own inherits. Likely why photographer pages took months to index (Task 3).
      After deploy: verify live, then request indexing in GSC + Bing for the
      14 photographer pages.
- [x] **#1 Contributor emails public.** Live homepage HTML had 2 contributor
      emails + `submission_notes` (`select("*")` in 3 contributor fetchers).
      Also in 3 committed snapshots `seo-reports/11-09-2026/url-inspections/*.html`
      (repo is **public**). Code fix in batch 1; Carles untracks the snapshots.
      Open: rewrite git history to purge them (destructive, force-push; decide);
      Supabase-side lock on `contributors.email` for anon (with #16).
      Exposed: Carles's own address + the one other contributor (akiuonsen).
      Decided 2026-10-20 (Carles): no notice to the contributor.
      **Decided 2026-10-20: purge the 3 snapshots from git history** (public
      repo). Procedure written 2026-10-20:
      `docs/prompts/2026-10-20/purge-snapshots-history.md` (committed `e0ccc29`).
      Scope checked read-only: only `main` holds the 3 files (added `25667e9`,
      `efb9cec`, `7b442d4`); the 2 emails are in no other file in history; every
      `main` commit from `25667e9` on gets a new hash, final tree unchanged.
      **Purged 2026-10-20 (steps 1–7 done).** git-filter-repo 2.47.0
      `--sensitive-data-removal`: 42 of 918 commits rewritten, first changed
      `25667e9`; tree unchanged (`205b847…`); both emails 0 hits in
      `git log --all -S` on the rewritten repo; 0 PR refs, 0 forks, no
      rulesets. Force-pushed `main` `8d071bd → 9dfbe8b`; working copy reset
      to `origin/main`. Correction to the procedure: a 4th file in the same
      folder, `tested-live-page-js-console-messages.md`, *was* committed
      (`25667e9`); it has no emails and stays.
      GitHub Support ticket **#4884318** (opened 2026-10-20, "Repository-Funktionen
      → Branches") to drop cached views + GC old SHAs. Until it's closed,
      old commits open by direct SHA URL.
      **Next (after Support confirms):** step 8: delete `aaa_repos/_purge`
      and `_backup/mosaic-photography-pre-purge-2026-10-20.git` (still has
      the emails), keep `_backup/commit-map-2026-10-purge.txt`; check
      `github.com/Carles11/mosaic-photography/commit/25667e9` → 404.
      Never push from a clone made before 2026-10-20 19:30 (re-clone).
      **Step 8 done 2026-10-23.** GitHub Support (#4884318, 22 Oct): unreferenced
      commits cleared. Verified (Carles, incognito): old `25667e9` → 404, new
      `e7b9c64` opens. Deleted `aaa_repos/_purge` and
      `_backup/mosaic-photography-pre-purge-2026-10-20.git`; only
      `_backup/commit-map-2026-10-purge.txt` kept. Purge closed. Still open from #1:
      Supabase-side lock on `contributors.email` for anon (→ #16).
      **Old → new hashes** (cited in this file and elsewhere; old ones below
      are left as written):
      `25667e9→e7b9c64` `efb9cec→d8a9622` `7b442d4→4682d63`
      `56ddd34→452ae1b` `fe998d7→b580f14` `9c34433→661782d`
      `c505bf7→7620167` `63d849c→08b8a57` `4880ef5→923cc48`
      `e0ccc29→e06b793`. Full map: `_backup/commit-map-2026-10-purge.txt`.
- [x] **#2 `/api/download-image` open proxy** (prefix check, follows redirects).
- [x] **#3 Service worker caches Supabase REST** responses for 5 min, keyed by URL.
- [x] **#4 JSON-LD not escaping `<`** (14 `dangerouslySetInnerHTML` blocks).
- [x] **#6 Photographer-page Nude/Safe filter** checks `"true"`, data is
      `"nude"`/`"not-nude"` → "Safe" shows nude images.

Batch 1 shipped `63d849c` (2026-10-20; Claude Code with the prompt above;
lint/tsc/tests clean). **Verified live 2026-10-20:** canonicals are each
page's own URL (`/` → `https://www.mosaic.photography`, photographers incl.
`de-la-vaudere`, legal, about, toolkit); homepage has 0 emails and 0
`submission_notes`; 3 JSON-LD blocks, 0 raw `<`; download route returns 400
for `cdn.mosaic.photography.evil.com` and `http://`; `sw.js` has no
`supabase-api` cache. 3 snapshots untracked (still in git history).
Indexing requested in GSC 2026-10-20 (Claude, Chrome): holland-day,
von-bucovich, brigman, brady, weston, cameron, demachy, hudson-white,
von-gloeden, stieglitz (10, daily quota hit). URL Inspection showed
holland-day already indexed; von-bucovich + brigman "Crawled – currently not
indexed". **Still to request: durieu, von-plueschow, de-la-vaudere, moulin
(2026-10-21).**
2026-10-21: durieu requested; quota hit on the next one. **Still to request:
von-plueschow (already indexed; re-request so Google sees the fix),
de-la-vaudere, moulin, plus the new `/photographers` hub (2026-10-22).**
**2026-10-21: all 4 requested (see Task 3 GEO, second batch). All 14
photographer pages + hub now requested in GSC.** Bing: manual URL Submission quota is **0** for this site, and
the BWT IndexNow page didn't load → submit via IndexNow API instead.
All 14 photographer URLs submitted via IndexNow API 2026-10-20 → HTTP 200.

### Batch 2 — homepage payload (prompt `docs/prompts/2026-10-20/homepage-payload-and-meta.md`)

- [x] **#13** image rows (`url`, `created_at`) + photographer biographies sent
      to the client; merged into the payload prompt (see Task 3, 2026-10-20).
      Done locally 2026-10-20 (Claude Code): slim `HomeGalleryImage` /
      `HomePhotographer` types mapped in `page.tsx` (JSON-LD keeps full rows);
      meta description 141 chars. Dev HTML 1,231,612 → 934,931 B (−24%),
      RSC payload 955,655 → 658,516 B (−31%). tsc + lint clean; gallery,
      lightbox, color filter checked in Chrome. Shipped `4880ef5`.
      **Verified live 2026-10-20:** homepage 1,209,915 → **912,294 B**, RSC
      payload 945,958 → **648,369 B**; new meta description (141 chars) live;
      H1, 83 `<img>`, JSON-LD intact; `biography_md` 0, emails 0, canonical OK.
      Not scheduled (Carles decides): render first ~60 images + fetch the rest
      from an own route handler. Trade-offs: shuffle seed, filters run on the
      full list client-side, comment counts, images after N leave the HTML
      (still in image-sitemap + photographer pages). Remaining weight is mostly
      `description` (lightbox caption) and repeated `base_url`.

### Later — not scheduled, Carles decides order

- [ ] **#7** Gallery mount effect writes `nudity: "nude"` over a saved "show
      all"; login race; filters not reset on logout; save errors ignored
      (rule 10). Confirmed in `Gallery.tsx`.
- [ ] **#14** Dark theme: middleware sets `x-theme` on the response, layout
      reads request headers → always "light"; `headers()` makes every route
      dynamic. Confirmed.
- [ ] **#16** RLS/storage policies: not in the repo. First step read-only:
      `select * from pg_policies` in the Supabase SQL editor (screenshot), then
      decide. Audit also proposes ownership check on `collection_favorites`,
      `UNIQUE(collection_id, favorite_id)`, comment length limit, avatars
      folder policy.
      **2026-10-23 — read-only check done** (Carles, SQL editor; Claude cross-checked
      web + mobile code). RLS is on for every table. Findings:
      - 🔴 `storage.objects` policy `open insert test`: anon + authenticated may
        INSERT into **any bucket**, no condition. `Allow all for avatars bucket`:
        anyone can read/overwrite/delete **any** avatar. No abuse so far: avatars
        3 files, all `<uuid>/avatar.jpg`; `store-public-images` 51 files, all
        owner = null (uploaded via dashboard, Dec 2025 + Jun 2026). Both apps only
        write `avatars/<userId>/avatar.jpg` (upsert); nothing in code writes
        `store-public-images`.
      - 🔴 `contributors`: SELECT `true` + anon column grant → `email` and
        `submission_notes` still public via the REST API (#1 not closed DB-side).
        Mobile uses `select("*")` (`fetchContributorBySlug.ts`,
        `fetchContributorsList.ts`), so a column REVOKE would break the store app.
      - 🟠 `user_profiles`: SELECT `true` ("public profile fields" — RLS is per
        row, not per column) → anyone can read every user's `email`, `filters`,
        `role`, `last-name`. Only cross-user read in code: web `CommentsContext`
        (`id, name` / `name` of comment authors). Mobile reads own row only.
      - 🟡 `qa_logs`: any logged-in user can read all rows; no code reads it.
      - 🟡 `favorites`: `true` SELECT overrides "own only"; needed by the public
        collection page (`profile/collections/[id]`), keep for now.
        `collection_favorites` INSERT doesn't check favorite ownership (low).
      Proposed staging (Carles decides): A) storage + qa_logs policies (no code
      change); B) `contributors.email` + `submission_notes` → private table, drop
      the columns, update both importer scripts; C) `public_profiles` view
      (`id, name`) for comments, web reads it, then drop the `true` policy.
      Order A → B → C approved (Carles, 2026-10-23). `user_profiles` has
      **134 rows** → 134 users' emails were readable via the anon key (no evidence
      of access). GDPR: Carles decides whether a notice/report is owed; aware
      since 2026-10-23 (`user_profiles`), 2026-10-20 (`contributors`).
      - [x] **Stage A done 2026-10-23** (Claude Code,
        `docs/prompts/2026-10-23/rls-a-storage-qa-logs.md` →
        `migrations/011_rls_storage_avatars_qa_logs.sql`, rollback block at the
        end). Run by Carles in the SQL editor: success. `pg_policies` now: 4 ×
        `avatars_*_own` ({authenticated}, own `<uid>/` folder) + `qa_logs`
        `Allow insert when authenticated`. Verified: anon upload to `avatars`
        and `store-public-images` → 403 "new row violates row-level security
        policy"; web avatar upload / replace / remove while logged in → OK.
        Mobile avatar upload not tested yet (same policy + path). Side note:
        mobile `deleteAvatar` has no callers (no remove button in the app).
      - [x] **Stage B done 2026-11-04** (Claude Code,
        `docs/prompts/2026-11-04/rls-b-contributors-private.md` →
        `migrations/013_contributors_private_contact.sql`, rollback block at the end).
        Pre-checks: `contributors.id` = uuid; trigger `handle_contributors_updated_at`
        only sets `updated_at`. CSV backup outside git
        (`WEBs\Mosaic\Supabase\contributors-before-013-2026-11-04.csv`). Run by Carles
        in the SQL editor: success. Verified: `email` / `submission_notes` gone from
        `contributors`; `contributor_private` 2 rows, 2 emails, RLS on, 0 policies,
        0 anon/authenticated grants. Both importer scripts write `contributor_private`.
        Live `/community/photography` + `/elcarles78` render (2 contributors, 14 images).
        Mobile store app checked by Carles 2026-11-04: Home "From the community" shows
        both contributors, both detail pages open with photos. Commit `7819fbd`.
        Ponytail review: ship. **Skipped (rare, visible error):** if the private insert
        fails after the contributor insert, a re-run takes the "already exists" path and
        never writes the email → fix = upsert `contributor_private` (`onConflict:
        contributor_id`) in that branch, ~5 lines per script.
        Seen on `/community/photography` (not fixed): Twitter description says "public
        domain photographs by legendary photographers" (wrong for community, CC BY);
        the "Unlike the public domain archive" paragraph appears twice.
      - [x] **Stage C done 2026-11-05** (Claude Code,
        `docs/prompts/2026-11-05/rls-c-public-profiles.md` →
        `migrations/014_user_profiles_public_view.sql`, rollback block at the end).
        Pre-check: `user_profiles` already had 4 own-row policies (incl. SELECT
        `auth.uid() = id`), so only `"Allow read of public profile fields"` (`true`) was
        dropped. New view `public_profiles` (`id`, `name`, only users who have commented;
        security-definer on purpose, advisor will flag it). Web `CommentsContext` reads
        author names from the view; every other `user_profiles` read is own-row (web +
        mobile, checked). Run by Carles in the SQL editor: success. Verified as `anon`:
        `user_profiles` 0 rows, `public_profiles` 6; `pg_policies` = the 4 own-row
        policies. Ponytail review: ship. lint/tsc/tests clean. Mobile: nothing to port.
        Not changed (out of scope): anon/authenticated still hold full table grants on
        `user_profiles` (TRUNCATE etc. not reachable via REST); policies protect it.
        Commit `0aea956`, **verified live 2026-11-05:** deployed chunk reads
        `public_profiles`. The commenter in Carles's screenshots shows "User 5d96ba71…"
        because that account has no `user_profiles` row (fallback, same as before).
      - [x] **Comment moderation, 2026-11-05** (found while checking Stage C live).
        One account (`5d96ba71-6609-4dcc-b0d9-86cc5cf98873`, signed up 2026-08-29,
        no profile) posted **18 explicit sexual comments in 28 min** on 29 Aug on nude
        images, incl. `moulin_jeune-fille-nue-debout` (one of the 18 flagged images),
        `von-plueschow_naked-boy-in-stream` and `von-gloeden_two-naked-youths-hugging-garden`
        (both **not** flagged). Backup CSV outside git
        (`WEBs\Mosaic\Supabase\comments-5d96ba71-before-delete-2026-11-05.csv`).
        Found: `reports.reports_comment_id_fkey` → `comments` is ON DELETE CASCADE; 0
        reports pointed at these comments. Deleted the 18 (guarded: count = 18, reports
        = 0). Account banned (`auth.users.banned_until = 2999-12-31`; undo: set null).
        The only other report ever (`reports` id `93411bc8…`, mobile report button,
        2026-01-27, image 1410 `von-plueschow_naked-man-holding-sword`, "Inappropriate
        content") had sat `pending` 9 months: Carles looked at it, "young man, not a
        boy" → `status = 'rejected'`. Reporter: user since 2026-01-24, no other activity.
        **Gap:** nobody gets told about new comments or reports (both apps). Idea 4 in
        `docs/IDEAS.md`; Carles decides.
        Open (Carles, not today): look again at the two unflagged "boy"/"youths" files
        above against the minors list (Task 5).
- [x] **#9** Row count: live homepage carries 1,004 image rows, image sitemap
      1,000 unique → run `count(*)` on `images_resize`; if > 1,000, page with
      `.range()` + `.order("id")` in the sitemap script. (Audit's "exactly 1,000"
      reading was partly wrong: 1,010 entries = 1,000 + 10 homepage duplicates.)
      **2026-10-21:** `count(*)` = **1,165** (682 nude, 483 not-nude, all
      unique) → 165 images were never in the image sitemap. Fixed with #10
      (openCode, `docs/prompts/2026-10-21/sitemap-pagination-and-fail-loud.md`):
      `generate-image-sitemap.ts` pages with `.order("id").range()`.
      **Verified live 2026-10-21:** `image-sitemap.xml` 200, 1,175
      `<image:image>`, **1,165 unique** locs (was 1,000); index lastmod
      21:05 UTC. `sitemap.xml` resubmitted in GSC 18:46 → "submitted
      successfully" (image-sitemap row still showed 15 at that moment).
      Open decision (Carles): the homepage gallery has the same cap
      (`fetchGalleryImagesSSR.ts`, one query, no `.range()`) → 165 images never
      appear on `/`. Fixing it adds ~16% payload; tie it to the "render first
      ~60 + fetch the rest" idea under Batch 2. Same cap in
      `restore-missing-large-renditions.mjs` (fix with #12).
- [x] **#10** Sitemap scripts exit 0 on Supabase errors; refuse to write empty.
      **2026-10-21:** both scripts `process.exit(1)` on any Supabase error, on
      empty `images_resize`/`photographers`, and in the final `.catch` →
      postbuild `&&` chain stops, Amplify build fails, previous deploy stays.
      Failure path tested locally (fake table → exit 1, file md5 unchanged).
      Note: locally on Node 20.19 `@supabase/supabase-js` needs
      `NODE_OPTIONS="--experimental-websocket"` to run the scripts (Amplify
      is Node 22, fine). Part of the `.nvmrc` = 20 drift.
- [ ] **#11** Contributor importer writes during `--dry-run`; inserts before S3
      sync; no upsert. Fix before the next contributor import (RUNBOOKS 2).
- [ ] **#12** `restore-missing-large-renditions.mjs` treats any S3 list error
      as "empty folder" and overwrites. Fix before next run.
- [ ] **#8** Dates without `timeZone: "UTC"` (show a day early in the Americas).
      Claimed link to the homepage double mount is unproven.
- [ ] **#15** Write errors hidden (0-row updates under RLS look like success);
      avatar deleted before DB update.
- [ ] **#17** Tests: download route, filter persistence, S3 folder picker;
      `identity-obj-proxy` missing; run `yarn test` in `amplify.yml`.
- [ ] **#18** ~10 places build CDN URLs by hand (rule 1); homepage JSON-LD
      hardcodes `/w600/`.
- [ ] **#19** Dead code (~3,000 lines, 6 unused deps, tracked junk like
      `src/app/layout.tsx.bak`, `src/critical-above-the-fold.css.bak`, `aws/`).
      Includes the orphaned `next-sitemap.config.js` (Task 3).
- [ ] **#20** Repeated work per request (double photographer fetch, lightbox
      slides rebuilt every render, favorites refetch on token refresh).
- Not checked by the audit: live RLS, Amplify env vars, Python scripts,
  toolkit templates, most of the collection page; no `next build` run.

Porting to mobile: #1 and #16 apply (same Supabase tables; check what the app
selects from `contributors`). #5, #2, #3, #4 are web-only. #6: check whether
the app's nudity checks read `"nude"` correctly.

---

## Task 5 — Keep or close Mosaic (cost, audience, monetization)

`[~]` **Goal:** decide with numbers whether Mosaic stays online. Carles's rule
(2026-10-23): it must at least cover its costs within 6–7 months (~May 2027);
if it keeps losing money, close everything. Working doc:
`docs/strategy/2026-10-keep-or-kill.md`.

**2026-10-23 — first data** (AWS read live by Claude in Chrome; rest from Carles):
- AWS (account `423623842495`, payer of the org; only Amplify app = Mosaic):
  $484.50 over 12 months, Sep 2026 $40.64. **Firewall (Amplify WAF $15 + WAF
  $8.41) ≈ $23.40/month + VAT**, more than half the bill. Data transfer
  $7.75–13.81, compute ~$1.5, S3 $0.13, Route 53 $1, VAT 19 %.
- Supabase Free; domain $51.68/year; Apple Developer $99/year (**renews
  2026-11-16**); Google Play paid once. Total ≈ $53/month today, ≈ $25–28
  without the firewall (estimate).
- Revenue: **$0 ever** (Awin never paid).
- App Store, 30 days to 2026-10-22: 58 first-time downloads (+41.5 %), 10.7K
  impressions (+162 %), 213 page views, conversion 0.7 %.
- Web: ~48 sessions/day (GA4, Task 3); 134 registered users.

**2026-10-24:** "nude" = the traffic (Bing 98.6 % of 21.3K clicks/12 m on the
homepage; Google 347 vs 21 query clicks) → **keep "nude" on the web.** Awin
2026: TASCHEN 17 clicks, WhiteWall 364, 0 sales. Ko-fi $0 → option D out.
Photobook parked (results only). Details in the doc §2–3, §6.

**Next (one per session, in order):**
- [x] Data: GA4 monthly sessions 12 months; Awin clicks per programme; Google
      Play installs; App Store 12 months. Fill §2–3 of the doc. (2026-11-06)
      2026-11-06: **GA4 done** (doc §3.1): 26,578 sessions in 12 months, peak
      Dec 2025 3,702, Oct 2026 1,480 (lowest). Foreign wedding-style paths
      (`/natalie-and-alexander` etc., ~360 sessions) in the Mosaic GA4 property,
      not investigated. Still open: AWS Oct bill, Awin Retouch4me clicks, App Store
      12 months, Google Play.
      Later same day: foreign paths = 6 couple-name paths (**not weddweb**: pages of the domain's previous owner, a wedding-photography site, live 2019–2021 per Wayback; checked 2026-11-06) on
      `www.mosaic.photography`, 28 Dec–20 Jan only, 479 sessions; Carles: leave it.
      **AWS Oct bill done** (doc §1.1): $33.86 incl. $17.76 firewall (billed until
      10-24); Route 53 $0. Run-rate without firewall ≈ $13/month incl. VAT →
      total fixed cost ≈ **$25.50/month**. Still open: Awin Retouch4me, App Store
      12 months, Google Play.
      **Awin done** (doc §2): YTD TASCHEN 25 + WhiteWall 386 clicks, 0 sales,
      nothing pending; Oct alone 126 clicks. Retouch4me absent from the report
      (links are Awin-tracked; unresolved). Enjox Toys still joined, never linked →
      Carles decides whether to leave it. Still open: App Store 12 months, Google Play.
      Enjox: **decided 2026-11-06 (Carles): leave as is** (joined, never linked, no effect).
      **App Store done** (doc §3.2): 247 first-time downloads lifetime (from 28 Nov
      2025), ~15/month after the launch burst; Oct 18. **Google Play done:** 88 new
      users in 12 months, ~13 installed devices (private dev account, second Google
      login in Chrome). → **Data item complete**; next: score §6 + fix the rule (§7).
- [x] Firewall: removed 2026-10-24 (disassociated in Amplify, web ACL
      deleted, budget alert `mosaic-monthly` $30). ~$28/month saved. Route 53
      zones already gone since 09-25. Details in the doc §1.1.
- [ ] **Hide images that could show nude minors** (found 2026-10-24: Bing and
      Yandex match Mosaic to such queries; von Gloeden / von Plüschow sets
      first). Carles reviews; no AI on the images. Plan in the doc §7.
      **Decision 2026-10-24 (Carles): locate only, do not hide or delete for
      now.** Review sheet prompt: `docs/prompts/2026-10-24/minors-review-sheet.md`.
      Ticked IDs get saved so the hide step can run later if he changes his mind.
      **2026-10-24 later — middle way chosen (Carles):** the 18 flagged images
      stay visible on the site but leave search: migration **012**
      `exclude_from_index` (run in Supabase, 18 rows), image sitemap + JSON-LD
      skip them, `cdn-robots/robots.txt` (18 Disallow, paths checked 200) —
      commit `a418bf8`. **Amplify build #136 FAILED:** `scripts/generate-cdn-robots.ts`
      and `scripts/review-sheet.ts` import `ws`, which has no types, and
      `tsconfig` type-checks `scripts/`. Fix: `yarn add -D @types/ws` (prod
      still on build #135, site fine).
      Next, in order:
      - [x] Fix the build (`@types/ws`), push — `57bc946`. Checked live
            2026-10-25: none of the 18 files in `image-sitemap.xml` (1,157 image:loc).
            Amplify log line not checked.
      - [x] Upload `cdn-robots/robots.txt` to the S3 bucket root — done 2026-10-25.
            The bucket root is private (policy only opens `mosaic-collections/`,
            `mosaic-collection/`, `advertisers/`, `logos/`, `fonts/`), so a statement
            `PublicReadForRobotsTxt` (GetObject on `robots.txt` only) was added to the
            bucket policy. Checked: 200, `text/plain`, identical to the repo file,
            18 Disallow; `test.txt`/`test.png` in the root still 403, images 200.
            Re-uploading after `generate-cdn-robots.ts` needs no policy change.
      - [x] Removal requests: **skipped, decision 2026-10-26 (Carles): robots.txt only.**
            The 18 images = 107 live CDN URLs (6–7 sizes each); GSC Removals / Bing
            Block URLs are per-URL and temporary. Coverage checked 2026-10-25: GSC has
            Domain property `mosaic.photography` (covers `cdn.`); Bing lists
            `mosaic.photography` (subdomain coverage untested). Re-check in a few weeks
            with a Bing/Google image search for the filenames.
      - [x] Mobile follow-up: **decision 2026-10-26 (Carles): option (b), the 18 stay
            visible in the app** (same as web; the app is not indexed). No code, no release.
            Watch App Store review notes if Apple ever flags content.
      - [ ] Re-run `scripts/generate-cdn-robots.ts` whenever the flag changes.
- [ ] Score the monetization options (§6), incl. the photobook; fix the
      decision rule with a date and a number (§7).
      **Parked 2026-11-06 (Carles):** other apps first; pick up later. Draft on
      the table (not decided): one money test = E paid high-res packs, non-nude
      first (payment-provider nudity policies unchecked) + H curator page; B/C/F
      not now; rule draft: checkpoint 2027-02-28 (≥1 sale, else minimum mode),
      final 2027-05-31 (Mar–May revenue ≥ costs ≈ $77, else close in June).
      Bar: ≈ $25.50/month, ≈ $17 if Valhalio carries the Apple fee.
      Apple renewal (11-14) is not blocked by this: fallback already decided.
- [x] **Before 2026-11-16:** decide the Apple Developer renewal. (Decided 2026-11-16: not renewed, see end of this item.)
      **2026-11-04 (Carles):** waiting for the new Apple Developer account
      (lio@valhalio.com) to activate, then **transfer the Mosaic iOS app** there
      instead of paying two memberships. Facts checked (Apple "App transfer criteria"):
      both accounts must be active, not pending/changing, with the latest free +
      paid agreements accepted; app has ≥1 released version; not in review;
      TestFlight builds/testers removed and Xcode Cloud data cleared first.
      Mosaic has no IAP (Ko-fi only) and no Sign in with Apple, push or iCloud.
      **Risk:** if the new account isn't active before 11-16, transfer can't
      happen from a lapsed account → renew or accept the app leaving the store.
      **After transfer (web task):** `public/.well-known/apple-app-site-association`
      has `ACN2RLHS2A.com.carlosdelrio.mosaicphotographyapp` → swap to the new
      Team ID (bundle ID stays); new EAS iOS credentials for the new team.
      **Fallback decided (Carles, 2026-11-04):** if the Valhalio company account
      isn't active in time, renew the personal account for Mosaic. Reminder set
      for 2026-11-14 09:00 (Santiago).
      **2026-11-06 check (Carles, screenshot):** Valhalio enrollment submitted
      2026-11-02, account shows "Servicios Tecnologicos Valhalio SpA (Ausstehend)",
      "Ihre Registrierung wird bearbeitet". D-U-N-S received 10-26 and matched by
      Apple. Still pending → transfer not possible yet. Decision stays on 11-14.
      **Decided 2026-11-16 (Carles): do NOT renew the personal Apple Developer account for now**
      (first taken 11-13, recorded in rio-social-hub `brands/mosaic.md`; replaces the 11-04 fallback).
      The iOS app leaves the App Store when the membership lapses; the transfer to Valhalio is not
      possible from a lapsed account unless it is renewed later. **Android stays as is** on Google Play
      (one-time fee, nothing to renew unless Google asks). Task 7 Android close-out still applies.
      **Public fact changed (for the hubs' `facts/mosaic.md`):** iOS app no longer available once the
      membership lapses; Android app still available. No app claims for iPhone/iPad from then on.
      Next: read-only inventory of every app mention on the web (openCode,
      `docs/prompts/2026-11-16/app-mentions-inventory.md` → `docs/research/2026-11-16-app-mentions-inventory.md`),
      then Carles decides what to remove/reword (`/app`, `MobileApplication` JSON-LD, `llms.txt`,
      `apple-app-site-association`, banners). Also then: App Store promo text is moot; the 11-27 GEO
      re-check query M3 ("iPhone app…") will no longer be answerable by Mosaic.
      **2026-11-16, inventory done** (openCode): `docs/research/2026-11-16-app-mentions-inventory.md`.
      App Store listing still live that day (1.4.0, "Free on iPhone and iPad"). Places that claim iOS:
      `src/app/layout.tsx:167` (Organization `sameAs`, hardcoded, every page), `FooterAppBanner.tsx`
      (every page), `HomeAppBanner.tsx`, `AppHero.tsx`, `src/app/app/page.tsx` (meta/OG/`WebPage` text,
      `MobileApplication` `operatingSystem` + `downloadUrl`), `AppScreenshots.tsx` (iPhone shot),
      privacy policy l. 133 heading, `public/.well-known/apple-app-site-association`. Android parts,
      `/app` route, sitemap/IndexNow entries and `llms.txt` stay.
      **Decided 2026-11-16 (Carles): wait. Nothing is prepared or changed until the App Store listing
      actually goes down; then reopen this with the inventory.** Open question for then: delete or keep
      the `apple-app-site-association` file. Outside the repo: AlternativeTo listing (social hub).
      Watch: the scheduled task "Mosaic – Monday brief" (Mon 08:52 Santiago) now checks the App Store
      listing each week and puts "iOS app is off the App Store" first in its report when it is down.

- **2026-12-31:** Carles's idea (paid photographs; buying several earns the Mosaic book, also sold at a fixed price) queued as **t14** in `docs/NEXT-SESSION.md`, plan first, web only. Traffic comes first: **t13** (why Google brings no users; nude niche on the web).

Porting to mobile: app monetization options (§6 F) are mobile work if chosen.


---

## Task 6 — Moderation alerts

`[x]` **Goal:** Carles hears about reported content without checking the database.
From `docs/IDEAS.md` Idea 4, **decided 2026-11-06 (Carles):** email to
`mosaic@rio-frances.com` on every new report (comment or image). **No email per
comment.**

- Route: DB trigger on `public.reports` → `pg_net` → Resend HTTP API, key in Supabase
  Vault (`resend_api_key`). No Edge Function (Edge Functions can't use SMTP ports 25/587,
  so Carles's own SMTP was dropped). Resend account to be created by Carles with
  `mosaic@rio-frances.com` (alias of his mailbox). Without a verified domain, Resend
  only delivers to the account address, which is exactly the one recipient we need.
- Prompt: `docs/prompts/2026-11-06/report-email-alerts.md` (Claude Code, migration 015).
- [x] Carles: Resend account + API key (Sending access), stored in Vault (2026-11-06).
- [x] Migration 015 run + test report → email received → test row deleted (2026-11-06).
- Later (not decided): weekly digest of new comments; report button on the web
  (today mobile only).
- **2026-11-06, migration 015 written, not run yet** (`migrations/015_report_email_alerts.sql`,
  runbook section 7). Findings:
  - Id types disagree: `comments.image_id` is text (migration 004), `reports.image_id` a
    number (mobile model), `images_resize.id` "uuid/text" in `docs/data-model.md`. The
    trigger compares them as text, so it works whatever the column check shows.
  - The mobile sheet (`ReportBottomSheet.tsx`) can send `comment_id`, `image_id` and
    `reported_user_id`, and `reason` can be free text. A report with only a user gets the
    plain subject `Mosaic: new report`; the subject is kept to one line.
  - `pg_net` keeps responses only 6 hours, so check a failed send soon. `reports` stays the
    record of what came in.
  - Revoking EXECUTE is safe: Postgres checks it at `CREATE TRIGGER`, not when firing
    (`trigger.c`). Check 2 in the migration confirms it live.
  - One email per report with no rate limit: a signed-in user could flood the mailbox and
    use up the Resend quota. Reports still save. Not addressed.
- **2026-11-06, live and verified** (Carles, SQL editor; Claude checked each result).
  Column check: all ids as expected (`reports.image_id`, `comments.image_id`,
  `images_resize.id` all bigint; the "text" note above was wrong, harmless). Vault secret
  `resend_api_key` added. 015 ran: success. Check 2 (insert as `authenticated`, rolled
  back): no permission error. Test report (image 1410) → email in the **inbox** of
  `mosaic@rio-frances.com` within a minute, all fields correct → test row deleted by id
  (1 row).
  - Check 1 was **true/true**, not false: `net.http_request_queue` and `net._http_response`
    belong to `supabase_admin`, which grants all rights to `PUBLIC` (Supabase's default
    pg_net setup). Our role can't revoke it (tried: no effect). **Not reachable from
    outside:** Data API exposed schemas = `public`, `graphql_public` only (screenshot
    2026-11-06). Rule added to RUNBOOKS §7: never expose `net` (or `vault`).
  - Seen, not changed: Data API "Automatically expose new tables" is **on** (Supabase
    recommends off). Carles decides.
  - Branch `feat/report-email-alerts` (`0b3988e` + this note), merged to `main`.

Porting to mobile: nothing to code (the trigger fires for app reports too).

---

## Task 7 — Mobile: logged-out taps on favorite / comment

`[x]` **Goal:** a logged-out user gets clear feedback every time on the image actions.
Bug reported by Carles 2026-11-10 (store app, not logged in). **Scheduled: next session
("weiter").** Not investigated yet.

- Heart (favorite): tap does nothing. No toast, no login prompt.
- Message icon (comments): toast "debes estar logeado" shows only the **first** tap;
  later taps show nothing.
- Expected: same login hint on every tap, for both icons (or open the login screen).
- Where to look first (mobile repo `C:\mosaicapp`): the favorite and comment buttons on
  the image/lightbox screen and the toast helper (likely a "shown once" flag or a
  toast id that dedupes).
- **2026-11-10, read-only check (Claude):** likely cause of the heart bug: the lightbox
  (`ZoomGalleryModal`) is an RN `<Modal>` and the only toast host (`MosaicToast`) is in
  `app/_layout.tsx`, so the toast renders under the Modal; the lightbox heart also never opens
  login. Comments have no toast at all (the sheet shows a login line); "first tap only" not
  pinned down yet (suspects: `index={1}` with one snap point, state not reset, close/open race).
  Prompt: `docs/prompts/2026-11-10/mobile-logged-out-image-actions.md` (openCode).
- **2026-11-10, fixed in code, verified in the Android emulator** (EAS development build,
  Metro on port 8082 because 8081 was busy with another project). Mobile branch
  `fix/logged-out-image-actions`, 7 files, ~34 lines:
  - Heart: the lightbox now closes, shows the toast and opens `/auth/login`; `<MosaicToast />` is also
    rendered inside `ZoomGalleryModal`'s Modal, so the download-panel toasts show there now as well.
  - Comments: `index={1}` → `index={0}` plus `enableDynamicSizing={false}` (new pass-through prop on
    `BottomSheetModal`, comments sheet only). gorhom v5 adds a content-height snap point by default,
    so `index={0}` alone opened the sheet a few lines tall (follow-up prompt
    `mobile-comments-sheet-height.md`). The photographer-page lightbox 💬 was never wired; now it is.
  - Carles tested logged out (gallery + lightbox heart, comments ×3 in gallery/lightbox/photographer
    page) and logged in (favorite, comment send/delete): all OK.
  - Merged to mobile `master` as `f8f01e2` (commits `795b409`, `7fb017e`), pushed 2026-11-10.
    **iOS shipped as OTA 2026-11-10** (`eas update --channel production --platform ios`, runtime 1.4.0,
    update group `abc21b91-0718-4d21-b446-90b48035a641`, from `f8f01e2`; also carries `2e5eefa`, the
    11 Sep affiliate-link fix). Store build 47 = `36a3cb8`, JS-only diff to master. Supabase vars come
    from the committed `.env` (not in EAS env), same as build 47.
    **Android NOT shipped:** Play build 1.4.0 (30) is from `a0348f4` (before RNFirebase 24.1.0),
    fingerprint `2f59f67` ≠ master `3c71139`, but the **same runtime 1.4.0** → an OTA would reach it
    with mismatched native code. Needs a new production build + Play release (RUNBOOKS routine 6).
    Next session candidate.
  - **2026-11-11, Android submitted** (Carles, Git Bash). Bumped `version` + `runtimeVersion` to **1.4.1**
    (mobile `ea43235`, pushed) so build 30 (runtime 1.4.0, old native) can't receive future OTAs.
    Checked first: the only Android update on production/1.4.0 is `2e5eefa` (11 Sep). EAS build
    `b6855376-…` = **1.4.1 (31)**, fingerprint `7ce1ab8`, commit `ea43235`; `eas submit --latest` →
    Play production, release status COMPLETED (full rollout). Play Console 11-11 11:58: **"Wird überprüft"**.
    Next: when Play shows "Bei Google Play verfügbar", install from the store logged out and re-test
    heart + comments, then close Task 7. Consequence: OTAs from `master` (runtime 1.4.1) no longer reach
    iOS build 47 (1.4.0); the next iOS change needs a new iOS build (also needed after the Valhalio transfer).
  - Found on the way, not fixed: the mobile repo's `yarn lint` (ESLint "Cannot redefine plugin import")
    and `npx tsc --noEmit` (`ignoreDeprecations: "6.0"` invalid for TS 5.9) both fail on config, so
    the app has no working static check; plus one existing TS error in
    `fetchContributorsList.ts:35`. openCode under WSL writes CRLF (repo is LF) → consider
    `.gitattributes` `* text=auto eol=lf` in the mobile repo. Carles decides.
  - **2026-11-16, closed.** Play listing shows "Updated on Nov 11, 2026"; Carles installed **1.4.1** from
    Google Play and tested logged out: heart (gallery + lightbox) and comments (gallery, lightbox,
    photographer page) all give the login feedback every time. Android done. iOS has the same fix via
    the 11-10 OTA (build 47, runtime 1.4.0); no further iOS release planned (Apple account not renewed,
    Task 5). Still open, not scheduled: the "Porting to web" check below.
  - UX note from testing → `docs/IDEAS.md` Idea 5 (commenting hard to find).

Porting to web: check the web gallery handles logged-out favorite/comment taps the same way.

---

## Task 8 — Move Mosaic to full-automation (pilot)

`[~]` **Goal:** the agent does code, tests, commits, PRs and docs against GitHub; Carles verifies
and approves. Mosaic (web + the published app) is the pilot for the method.

- **2026-12-01, session 1 (audit, no changes):** both repos audited read-only. Full report in the
  Claude project doc `claude/2026-12-01-auditoria-full-automation.md` (Spanish).
- **2026-12-01, t00:** working layer added in PRs on branch `t00-full-automation` in both repos:
  workflow section in `CLAUDE.md`, `docs/STATE.md` (current state), `docs/NEXT-SESSION.md` (queue,
  t01–t12 and pilot tasks p1–p6), `docs/GOTCHAS.md`, `docs/COSTS.md`, `docs/ACCOUNTS.md`,
  `docs/ROADMAP.md`, and CI on pull requests.
- **2026-12-01, t00 merged** (Carles): web PR #1, mobile PR #2. CI green on both; the production
  build after the merge is live. t01 step 1 done the same day.
- **From now on:** this file stays the history and backlog (append under the task, as before).
  Current state is `docs/STATE.md`; what runs next is `docs/NEXT-SESSION.md`. Open items here get
  scheduled there only when Carles decides.
- **Open first:** t01, a security task; its details are kept out of this public repo until closed.
- **2026-12-01, t02:** mobile PR #3 (`t02-delete-user-auth`, `ok+review`): the `delete-user` edge
  function verifies the access token with `auth.getUser` instead of decoding it. Waiting for
  Carles: merge, deploy the function, then switch off the dashboard's legacy JWT verification.
- **2026-12-01, t02 deployed:** PR #3 merged (`3f85797`), function deployed from the dashboard,
  legacy JWT verification off; a made-up token gets 401 from the function. Throwaway-account
  deletion still to be checked in a development build (t06 pass).
- **2026-12-01:** stale Amplify branch `beta-deploy` disconnected (Carles's decision); only `main` is connected.
- **2026-12-01, t01 step 3:** web on the new Supabase keys (Amplify variables, production redeploy
  checked live), `delete-user` secret and local `.env` files updated by Carles.

Porting to mobile: the mobile repo gets its own `CLAUDE.md`, CI and a preview workflow in the
sibling t00 PR; it uses the docs in this repo.

---

## Porting to mobile

The `/app` route in the web sitemap is the landing page for the mobile app.
When a task above is finished, port it:

| Web task | Mobile follow-up |
|---|---|
| New photographers | Nothing to code — same Supabase tables. Verify the app's fetchers page in the new rows and the CDN sizes the app requests exist. |
| New affiliate partners | The app needs its own toolkit/resources surface + affiliate disclosure. Check store policy on affiliate links before shipping. |
| Photographer pages GEO (2026-10-21) | Brady's name fix is already live in the app (same table). Consider showing `intro_md` first on `PhotographerDetailScreen`; App Store wording check (Task 3 GEO step 2). |
| Exclude flagged images from index (2026-10-24) | **Decided 2026-10-26: nothing to port** — the 18 stay visible in the app (option b). If Apple review ever objects, filter `exclude_from_index = true` in the 6 files that read `images_resize` and release. |
| RLS Stage B, contributor contact private (2026-11-04) | Nothing breaks (`select("*")` just returns fewer fields). Cleanup only: drop `email` + `submission_notes` from `src/4-shared/types/contributor.ts`; no release needed for it. |
| Traffic drop | Web-only (search indexing). The mobile equivalent is store listing / install analytics — track separately. |

---

## Conventions for this file

- One `##` section per task; keep the status marker on the first line updated.
- Add findings under the task instead of opening new files — this is the single
  working list for the web project.
- When a task is done, move it to a `## Done` section at the bottom with the date.
