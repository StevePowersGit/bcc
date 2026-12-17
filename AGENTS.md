# Agent instructions: Boulder Circus Center website

You are editing the static Astro website for the Boulder Circus Center (BCC). It replaces a WordPress + Avada install. Preview lives at https://dev.bouldercircuscenter.net/; the production domain (bouldercircuscenter.net) has not cut over yet. Read this file and `docs/editing.md` before making changes.

The site's job is to inform visitors and route them to the right external service: iClassPro for youth registration, FitDegree for adult registration and schedules, Skedda for room bookings, forms.app for waivers. The site itself takes no payments and holds no accounts. Keep that division intact.

## The site at a glance

- Astro 7, static output, trailing-slash URLs (`/youth/`), directory build format.
- GitHub Pages hosting. **Pushing to `main` deploys.** There is no staging branch; a push publishes to the preview domain.
- No CMS. Content is Markdown and JSON in git.
- Node >=22.22.0. Run `nvm use` to match `.nvmrc` before installing or building.
- The only JS library is GSAP, used for one effect on the home page. Everything else is plain TypeScript in Astro `<script>` blocks. Do not add dependencies without asking.

## Repository map

| Path | Purpose |
|---|---|
| `src/content/pages/*.md` | Content pages (Contact, Waiver) rendered by `[...slug].astro`. Safest files to edit. |
| `src/data/offerings.json` | Class listings. Validated, but **not currently rendered by any page**. See "Known quirks". |
| `src/data/rooms.json` | Room specs and rates. Used by the home page and facilities page. |
| `src/data/schema.ts` | Zod schemas for the data files. Duplicated in `scripts/validate-content.mjs`; keep both in sync. |
| `src/pages/*.astro` | Home, Youth, Adult, Facilities, 404. Edit structure carefully. |
| `src/pages/[...slug].astro` | Renders every Markdown content page. |
| `src/layouts/Base.astro` | Shared shell: head, SEO, nav, footer, JSON-LD, global CSS imports. |
| `src/components/*.astro` | Nav, Footer, JsonLd. |
| `src/styles/tokens.css` | Design tokens: colors, fonts, type scale, spacing. Prefer tokens over one-off values. |
| `src/styles/base.css` | Reset and element defaults (headings, links, focus). |
| `src/styles/components.css` | Shared classes: sections, buttons, cards, grids, header, footer. |
| `redirects.json` | Old URL → new URL map. Postbuild turns it into meta-refresh stubs. |
| `scripts/` | `check-copy`, `validate-content`, `new-page`, `postbuild`, `mirror-to-od`. |
| `docs/` | `editing.md` (recipes), `architecture.md` (stack; partly stale), `deploy.md` (DNS and cutover). |
| `.github/workflows/` | CI and deploy. Do not edit unless asked. |
| `dist/` | Generated. Never hand-edit. |

## How pages work

Every page wraps its content in `Base.astro`:

```astro
<Base
  title="Adult Classes"
  description="One concrete sentence for search results and social sharing."
  jsonLd={optionalStructuredData}
>
  <section class="section">
    <div class="container">
      <h1>Adult classes</h1>
      ...
    </div>
  </section>
</Base>
```

- `Base` appends ` · Boulder Circus Center` to the title unless the title already contains it. Content page titles double as nav labels, so keep them short ("Contact", "Waiver").
- `Base` handles canonical URL, Open Graph, Twitter cards, fonts, favicons, skip link, nav, and footer. Do not duplicate any of that in a page.
- Optional props: `canonical`, `ogImage` (site-relative path), `noindex`, `jsonLd`.
- The deploy workflow sets `PUBLIC_PREVIEW=true`, which makes every page `noindex` on the preview domain. That is intentional; do not remove it.

**Section rhythm.** Pages are stacks of `<section class="section">`, each wrapping a `.container`. Backgrounds alternate: plain white, `section--cream`, `section--purple`. Purple sections get white headings automatically. Give each section an `id` when it is a link target, and `aria-labelledby` pointing at its heading (or `aria-label`).

**Markdown content pages** (`src/content/pages/*.md`) render inside `article.section > .container.prose`. The `h1` comes from frontmatter, so start body headings at `##`. Frontmatter schema (all enforced by Zod):

```yaml
---
title: Contact            # required; also the nav label
description: ...          # required; one sentence, concrete
nav: true                 # default false; true adds it to the main nav
order: 50                 # default 99; lower sorts earlier
updated: "2026-12-17"     # required; quoted YYYY-MM-DD; bump it when you edit
noindex: true             # optional; hides from search
---
```

**Navigation** is generated: Home, Youth, Adult, Rental are fixed in `Nav.astro`, followed by content pages with `nav: true`, sorted by `order`. Current orders: Waiver 40, Contact 50. To add a page to the nav, set `nav: true` and pick an `order`. Do not hand-edit nav links. Note the facilities page is labeled "Rental" in the nav but titled "Facilities" on the page; that is deliberate.

## Recipes

### Add a page

```bash
npm run new:page about
```

Edit `src/content/pages/about.md`. Set `nav: true` and an `order` if it belongs in the nav. Set `updated` to today. Start headings at `##`.

### Edit copy on a content page

Edit the Markdown. Bump `updated`. Run `npm run check`.

### Edit copy on an Astro page

Edit the text in `src/pages/*.astro`. Keep markup and classes intact unless the change is structural. **Exception: `youth.astro` carries verbatim WordPress copy at the client's request. You may change formatting and markup, never the words.** The copy checker skips that file; you still may not rewrite it.

### Change class or room data

Edit `src/data/offerings.json` or `src/data/rooms.json`, then run `npm run check`. IDs are lowercase-hyphenated and unique. Rates and dimensions are strings with the exact typography the site uses: `$35/hour`, `35′ × 60′`, `18′ 6″` (prime marks, not apostrophes). If you change a schema field, update both `src/data/schema.ts` and `scripts/validate-content.mjs`.

### Add a section to an Astro page

Follow the existing pattern: `section.section` (optionally `--cream` or `--purple`) > `.container` > heading with `id` + `aria-labelledby` on the section. Reuse shared classes (below). Put page-specific CSS in the page's scoped `<style>` block, using tokens.

### Move or rename a page

Add an entry to `redirects.json`: `{ "from": "/old/", "to": "/new/", "reason": "why" }`. Both paths start and end with `/`; fragments like `/facilities/#rates` are allowed. GitHub Pages cannot do 301s, so postbuild writes meta-refresh stubs. Keep the old entry when content moves again.

### Take a page down temporarily

Add `noindex: true` to frontmatter and remove `nav: true`.

### Preview and build

```bash
npm run dev      # local preview, background mode if the harness supports it
npm run build    # astro build + postbuild (sitemap, redirect stubs, Open Design mirror)
```

## Design rules

The look is a circus playbill: deep purple, cream, slab-serif display type, sharp corners, restrained motion. Work within it.

**Tokens first.** Colors, fonts, sizes, and spacing come from `src/styles/tokens.css`. Key values:

- Brand purple `--bcc-purple: #302a81`, dark `#1f1a55`, light `#4a409e`. Semantic aliases (`--color-accent`, `--color-text`, etc.) are what components use.
- Cream `--bcc-cream: #f7f7f9` for alternating sections; ink `#1a1a2e` for text; muted `#6b6b7b` for secondary text.
- Display font: Alfa Slab One (`--font-display`), applied to `h1`–`h4` by base.css. Body: Lato (`--font-sans`). Both load from Google Fonts in `Base.astro`.
- Fluid type scale `--font-size-xs` through `--font-size-2xl`; spacing `--space-xs` (0.25rem) through `--space-3xl` (5rem).
- `--radius: 2px` (near-square corners), `--shadow` (subtle), `--site-max-width: 75rem`.
- On purple, secondary text is white at 75–90% opacity, matching existing sections.

**Shared classes** (in `components.css`; reuse before inventing):

- `.container`, `.section`, `.section--cream`, `.section--purple`, `.flow`
- `.display` (uppercase slab headings), `.lead` (larger muted intro), `.label` (small uppercase eyebrow)
- `.btn`, `.btn--secondary` (outline on light), `.btn--ghost` (white outline on purple/dark)
- `.card` with `.card__media` (3:2 image) and `.card__content`; cards get a 4px purple top bar
- `.grid--2` / `.grid--3` (auto-fit responsive grids), `.text-center`

**Scoped styles.** Page-specific CSS lives in that page's `<style>` block; Astro scopes it. Global CSS is only the three files imported by `Base.astro`. Do not add global styles or new stylesheets without asking. Prefer tokens; the occasional `clamp()` in scoped styles is acceptable when no token fits.

**Type and labels.** Write headings and button text in sentence case ("Book a room", "Rental policies"); CSS handles uppercasing for `.display`, `.btn`, and nav. Buttons are literal verbs, never metaphors. Paragraphs span the full container width; do not reintroduce a narrow measure without asking.

**Motion.** Existing motion is small: 0.2s color/transform transitions, card images scaling 1.04 on hover, and one GSAP spotlight on the home hero. The spotlight is disabled for `prefers-reduced-motion` and touch pointers, and any new motion must respect `prefers-reduced-motion` the same way. No scroll effects, parallax, or animation libraries beyond what is here.

## Copy rules

The site speaks in the BCC's voice, not a marketing deck's. Someone is deciding whether to book a class or a room: tell them what happens, what it costs, and where to go.

**Load the `no-ai-slop` skill** (`~/.config/opencode/skills/no-ai-slop/`) before writing or rewriting prose. It has detect and edit modes plus a self-check list. House rules on top of it:

- **No em dashes (—). Zero.** Rewrite with a period, comma, colon, or parentheses. `npm run check` fails on them.
- **No puffery.** The checker bans: delve, leverage, seamlessly, elevate, unlock, empower, fostering, tapestry, robust, world-class, testament to, pivotal, game-changer, cutting-edge, ever-evolving. The skill's fuller list also applies (streamline, facilitate, utilize, embark, harness, realm, beacon, multifaceted, meticulous, intricate, paramount, transformative, supercharge, and the rest). Say the concrete thing instead: a rate, a dimension, a day, a name.
- **Voice:** warm, direct, second person, plain nouns. Active voice. Short sentences over stacked clauses.
- **Headings and buttons are literal**, sentence case. No metaphor headlines. The 404 playbill ("This act has left the ring") is the one deliberate playful exception, from a client-approved design pass. Do not extend that tone to other pages.
- **Keep old-site facts.** Dimensions, rig points, rates, policies, and the allergy/insurance wording came from the WordPress site. Clarify grammar around them; never change the facts. If two sources disagree, flag it to the human (see "Known quirks"); do not pick a winner.
- **Meta descriptions and JSON-LD strings count as copy.** They appear in search results and are scanned by the checker.
- The checker scans every `.astro`, `.md`, and `.json` file under `src/`, including data files. Run `npm run check:copy` for a quick pass.

## Links, images, accessibility

**Links.**

- External links (anything leaving the site: portals, socials, maps, app stores, PDFs on other hosts) get `target="_blank" rel="noopener"`. Social profile links in the footer also carry `rel="me"`.
- In Markdown, write external links as HTML anchors so they can carry the attributes: `<a href="https://..." target="_blank" rel="noopener">Label</a>`.
- Internal links are plain, root-relative, trailing slash: `/facilities/`, `/facilities/#rates`. Never `target="_blank"` on internal links. `mailto:` and `tel:` stay plain.

**Images.**

- Go in `public/images/`, WebP (the white nav logo is a PNG exception). Name them by subject: `facilities-trixie.webp`, `youth-trapeze.webp`.
- Always set explicit `width` and `height` attributes matching the file's aspect ratio. Use `loading="lazy"` for anything below the fold.
- Alt text describes the actual scene ("The Trixie Room, an upstairs studio with a sprung oak floor..."), not keywords. Decorative images get `alt=""`.
- Card media crops to 3:2, amenity media to 4:3; supply images that survive the crop.

**Accessibility.**

- Sections: `aria-labelledby` pointing at the heading's `id`, or `aria-label`. Nav regions have `aria-label`. Iframes need a `title`.
- Interactive targets are at least 44×44px (`.btn` enforces this).
- Focus styles are global (`:focus-visible`, 3px purple outline); do not remove outlines. On purple backgrounds, existing pages switch the outline to cream.
- Every embed has a fallback: a `<noscript>` link or a "not loading? open it directly" note. Keep that pattern for any new embed.

## SEO and structured data

- Every page needs a unique `title` and a one-sentence `description` with concrete facts.
- Canonical and OG tags are automatic via `Base`. Pass `ogImage` only when a page has a representative image.
- JSON-LD goes through the `jsonLd` prop; `JsonLd.astro` adds `@context`. Home and facilities carry `LocalBusiness`. Keep name, address, phone, and email identical everywhere they appear (footer, contact page, JSON-LD):
  - 4747 26th St, Boulder, CO 80301
  - +1-303-444-8110 / (303) 444-8110
  - bouldercircuscenter@gmail.com
- `sitemap.xml` and redirect stubs are generated at build; never write them by hand. `llms.txt` is planned but not built; do not invent references to it.

## Embeds and external services

Do not restyle or script inside third-party iframes. Keep fallback links next to each embed.

| Service | Where | Details |
|---|---|---|
| FitDegree schedule widget | `adult.astro` | `<div id="fd-live-schedule-widget" data-fitspot-id="325">` + `<script is:inline src="https://support.fitdegree.com/widget/fd-widget.min.js">` |
| FitDegree today widget | `index.astro` | `<div id="fd-live-schedule-today-widget" data-fitspot-id="325">`, same script |
| FitDegree portal | links | `https://app.fitdegree.com/t/dashboard?co=305&f=325` |
| iClassPro portal | `youth.astro`, links | `https://portal.iclasspro.com/bouldercircuscenter` |
| Skedda booking | `facilities.astro` | iframe `https://bcc.skedda.com/booking?embedded=true`, lazy-loaded, titled; direct link `https://bcc.skedda.com/booking` |
| forms.app waiver | `waiver.md` | iframe `https://go.forms.app/form/6b18a3baab6388dd4e526b9d` with a fallback link |

Contact routing: general inquiries → bouldercircuscenter@gmail.com; adult programming → classes@bouldercircuscenter.net; youth → youth@bouldercircuscenter.net; emergency building issues → powersquality@gmail.com. Youth director: Cressie Mae.

## Verify, commit, deploy

1. **Run `npm run check` before every commit.** It runs `astro check` (types + content schemas), `validate-content.mjs` (JSON data + redirects), and `check-copy.mjs` (em dashes + banned words). CI runs the same on every push and PR to `main`.
2. For visual changes, run `npm run dev` and look at the page. For build-pipeline changes, run `npm run build`.
3. Commit style matches the history: lowercase type prefix, short imperative summary. Types in use: `feat`, `fix`, `copy`, `style`, `chore`, `docs`, `perf`. Examples: `copy: trim home labels`, `feat: embed Skedda booking calendar`. One page per commit is fine.
4. Do not edit `.github/workflows/` unless asked.

### Getting changes in: the pull request protocol

Most contributors do not have merge access, and a merge to `main` is a publish. The path is a pull request:

1. Fork the repo (or branch from `main` if you have write access). Never commit directly to `main`.
2. Make the change, run `npm run check`, and commit in the style above. One page or one concern per PR.
3. Open a PR against `main` on `joshdavislight/bcc`. Say what changed, why, and which pages are affected. If you touched facts (rates, dimensions, policies, youth copy), call that out explicitly so the client can confirm.
4. CI runs `npm run check` on the PR. Fix anything it flags; do not ask for a merge with red checks.
5. A maintainer reviews and merges. Merging deploys to the preview domain, so the merge is the owner's call.

If you do have push access, still prefer a PR for anything beyond a trivial fix, and never push to `main` without the owner's go-ahead.

**Open Design mirror.** `npm run build` also mirrors the built pages into an Open Design project as self-contained HTML (`scripts/mirror-to-od.mjs`). Those files are generated snapshots for design exploration, never a source of truth. If a change arrives from Open Design, port it into the Astro sources; do not edit the mirror and call it done.

## Known quirks (flag, don't silently fix)

- **`offerings.json` is validated but rendered nowhere.** Live class info comes from the FitDegree and iClassPro widgets/portals. Editing `offerings.json` does not change the site today. `docs/architecture.md` claims otherwise and also claims Course/ItemList JSON-LD that does not exist; treat those lines as stale.
- **Trixie dimensions are 25′ × 31′** (client-confirmed 2026-12-17). The facilities prose is correct. `rooms.json` carried 31′ × 21′ from the old site; if you find that old value anywhere, fix it to 25′ × 31′ and run `npm run check`.
- **`youth.astro` is verbatim WordPress copy**, including its emoji heading, ALL-CAPS button, and words the checker would otherwise ban. Formatting-only changes. The checker skips it by design.
- **README status and architecture.md are partly stale** (they describe earlier phases). Trust the code over the docs when they disagree, and say so in your summary.
- The `--measure` token exists but paragraphs currently span the full container width by deliberate recent change.

## If something breaks

1. Read the error from `npm run check` or `npm run build`.
2. Check that JSON files parse and match their Zod schemas, and that Markdown frontmatter has all required fields (`title`, `description`, `updated`).
3. If a component change causes a failure, revert it and ask before redesigning components.
