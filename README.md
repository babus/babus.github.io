# babus.github.io

Personal portfolio site — live at <https://babu.work/>

## How this site is built

`index.html` is **plain static HTML**: every word on the page is in the served
markup, styled inline, with no framework and no build step. Fonts (woff2,
`font-display: swap`) and the profile photo (WebP with a JPEG fallback) are real
files under `assets/`. One small inline script at the end of `<body>` adds the
scroll-progress bar, hero cursor glow, fade-in reveals and number count-ups; the
page reads the same without it. The theme switch is a separate small script in
`<head>`.

It was converted mechanically (Dec 2026) from the design tool's self-unpacking
export, which shipped ~807 KB of base64 and showed non-JS crawlers only
"BS Unpacking...". Edit `index.html` directly from now on. The patch notes below
describe fixes made to the old bundle. The ones that still apply (metadata,
theme switch, mobile alignment, colour variables) are carried into the static page;
the loading mark and `<noscript>` fallback are gone because nothing unpacks any more.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page, static HTML (~114 KB, ~17 KB gzipped) |
| `assets/` | Self-hosted woff2 fonts and the profile photo |
| `Babu-Somasundaram-Resume.pdf` | Linked from the hero and the contact section |
| `og-card.png` | 1200×630 link-preview card (LinkedIn, Slack, X). Regenerate from `og.html` in the scratchpad if the copy or domain changes — the domain is drawn into the artwork, not just the meta tags. |
| `favicon.svg` | Browser tab icon (outlined paths, no font dependency) |
| `apple-touch-icon.png` | 180×180 home-screen icon for iOS |
| `.nojekyll` | Tells GitHub Pages to serve files as-is, no Jekyll processing |

## Patches applied on top of the bundle

Eight changes live on top of the generated file. **If you regenerate `index.html`,
re-apply all three** — otherwise each regression comes back silently.

### 1. Metadata (both heads)

The bundler emits `<title>Bundled Page</title>` and no meta tags, and the inner
template it unpacks carries no `<title>` at all — so after unpacking the tab
title would go empty. Both heads carry the real title, description, canonical
URL, favicon, and Open Graph / Twitter card tags:

- the **outer** head is what crawlers and link unfurlers see (they don't run JS)
- the **inner** template head is what the browser shows once the bundle unpacks

### 2. Contact résumé link

The "Résumé (PDF)" button in the contact section was copy-pasted from the
"Message me on LinkedIn" button next to it and its `href` was never changed, so
it sent people to LinkedIn. Fixed to point at the PDF. **This one should also be
fixed in the design source** — otherwise the next export reintroduces it.

### 3. Mobile alignment

A `<style data-patch="mobile-alignment">` block in the template head, scoped to
`max-width: 640px`. Both rules override inline styles, hence `!important`;
desktop is deliberately untouched.

| Fix | Why |
|---|---|
| Header pill padding → symmetric `16px` | Ships as `20px` left / `12px` right, tuned for the desktop row where the rounded CTA sits flush at the pill's rounded end. Once the row wraps on mobile the CTA moves left and that 8px difference reads as the whole header being off-centre. |
| Header nav links hidden | The anchor links render ~15px tall, far under the 44px minimum tap target, and wrap onto their own row — which is what made the header three rows deep. Hiding them collapses it to a single row: wordmark left, CTA right. Nothing is lost; every section they point at is on this one page, below. |
| Section eyebrow gets its own row | "01 — Work" etc. share a wrapping flex row with the heading under `justify-content: space-between`. When the pair fits, the eyebrow is pushed hard right; when it doesn't, it wraps hard left — so it landed differently in each section. |

### 4. Night Drive section

Adds section `05 — Off the clock` between Stack and Contact, linking the
[Trivandrum Night Drive](https://github.com/babus/trivandrum-night-drive) — a
separate repo served as a project page under the same domain. Contact renumbers
from 05 to 06, and a `#drive` link joins the header nav. The card reuses the
product-card markup so it stays native to the design, and the section eyebrow
follows the same `h2 + div` pattern, so the mobile rule above already covers it.

### 4a. Tamal in Off the clock

Section 05 now holds two cards side by side: the Night Drive and
[Tamal](https://github.com/babus/tamal), a Chrome extension and web page that
rewrite Malayalam script as Tamil script. Like the drive, Tamal's web page is a
project page on the same host, at `babu.work/tamal/`. The heading covers both
("A city you can actually drive. A script you can finally read."), the header nav
link reads "Off the clock" (the anchor stays `#drive`), and the `<noscript>`
fallback and `sitemap.xml` carry the new entry. The cards sit in an auto-fit grid
with a 420px minimum, so they stack on phones. The card's figures are counted
from the Tamal repo: 94 lines in `extension/tamal.js`, 24 cases in `test.js`.

### 4b. Night Drive retired (11 Dec 2026)

The Night Drive repo is now private, so its project page is offline. Its card, the
first half of the section heading, the `<noscript>` paragraph and the sitemap entry
are gone. Section 06 holds only Tamal, under "A script you can finally read." The
nav link and the `#drive` anchor are unchanged.

### 4c. Cookweek in Off the clock (11 Dec 2026)

Section 06 gets a Cookweek card before Tamal, linking to `cookweek.babu.work` (Cloudflare Pages, private
repo). The heading is two lines again ("A week you can actually cook. A script you can finally read."),
and the `<noscript>` fallback and `sitemap.xml` carry the entry. Card figures come from the Cookweek
repo: 158 dishes, 111 ingredients with IFCT 2017 or USDA sources, 28 tests.

### 5. SEO fallback and structured data

The bundle unpacks in the browser, so the raw HTML a non-rendering crawler sees
was 17 characters — `BS Unpacking...`. Two additions in the **outer** document,
which is the part served as plain HTML:

- A JSON-LD `Person` block in the head. It needs no JS to be read, so it works
  for every crawler, and it is what feeds name-search rich results.
- A `<noscript>` block in the body carrying the real headings and copy. The
  unpacker replaces the whole document, so browsers never see it; crawlers
  without JS now get 1,560 characters instead of 17. It mirrors the rendered
  content rather than adding to it — keep the two in step if the copy changes.

`robots.txt` and `sitemap.xml` sit at the repo root alongside them.

### 6. White flash and the loading mark

Three separate things, measured rather than guessed:

- **`color-scheme: dark`** on `html` in both documents, plus the matching meta.
  Before any stylesheet parses, the browser paints its own base canvas — white
  unless told otherwise. A `background` on `html` cannot reach that frame; only
  `color-scheme` can. This is the fix for the flash on every reload.
- **`html { background: #08080a }`** in the outer style. The outer document set a
  background on `body` only, and the canvas inherits that just once body paints,
  so a post-paint white window existed too (`html` computed to `rgba(0,0,0,0)`
  for the first 285 ms).
- **The loading mark.** The bundler emitted `sc-camel-view-box` instead of
  `viewBox`, so the SVG never scaled: its 1200×800 user units rendered 1:1 as a
  420 px lime ring anchored at (600,400) rather than a centred mark. Fixed the
  attribute and sized it to 132×88 with a slow opacity breathe.

Two things were tried and rejected, both with numbers:

- A fade-in on the incoming body. The runtime injects its stylesheet more than
  once (3 → 6 `<style>` elements between 137–240 ms) and each insertion restarts
  a CSS animation, so it faded to 0.45, snapped to 0, then faded in again.
- Splitting the 750 KB payload into an external file. A stub build a tenth the
  size painted only 48 ms sooner throttled, 80 ms unthrottled. Not worth losing
  the single-file property.

Roughly 240 ms of the remaining time-to-first-paint is parse and paint of the
document and is not addressable from here.

### 7. Variotype, the toolkit section and the Nov 2026 numbers

- **DesignDuel → Variotype.** Same product and codebase, renamed. The product card, its link
  (`variotype.com`), the Track-record point and the `<noscript>` paragraph all carry the new name;
  nothing on the page says DesignDuel any more.
- **Numbers recounted 13 Nov 2026** to match both résumé cuts and `linkedin-profile.md` in the
  social-content workspace, which holds the ledger and how each row is counted. Evidence strip:
  1,799 merges, 17,000+ tests, 215,000+ agent turns from 4,370+ prompts, 49B+ tokens. The AI-usage
  figures are floors (two transcript windows, the gap between them not retained), hence the `+`
  and the wording of the note under the strip. The revert figure is gone from the Method card.
- **New section `03 — Toolkit`** (`#toolkit`) between Method and Track record: the engineering
  toolkit every OGP Labs codebase runs on, with its own dated stat strip (counted from the
  toolkit's git history, 24 Apr – 12 Nov 2026) and four cards. It is plain markup in the
  template, not data, and follows the `h2 + div` eyebrow pattern so the mobile rule covers it. Its
  card grid uses `minmax(min(100%,420px),1fr)`: 2 × 2 on desktop, one column on phones. Track
  record, Stack, Off the clock and Contact renumber to 04–07, and a `Toolkit` link joins the nav.
- `Babu-Somasundaram-Resume.pdf` is the CoFounder-Architect `-Portfolio` build (photo kept, email
  and phone stripped).

### 8. Ink theme with a Light / Dark / System switch

- **Colours are CSS variables now.** Every hard-coded colour in the bundle (both documents) was
  rewritten to `var(--bg)`, `var(--text)`, `var(--accent)`, `rgba(var(--ov-rgb),a)` and so on. The
  values live in one `<style data-patch="theme">` block, injected into **both** heads (the outer
  document for the loading screen, the template for the page). A new colour is one edit there.
- **Light (ink) is the default:** paper `#f6f4ef`, ink `#16171a`, deep green `#1f5f4a`. **Dark ink:**
  `#0f1312`, `#eef1ee`, mint `#7fd3ad`. Lime is gone, including from `favicon.svg`.
- **The switch** sits in the header before "Work with me": Light / Dark / System. The choice is kept in
  `localStorage` (`theme`); with nothing stored the page is Light. System follows
  `prefers-color-scheme` live. It is wired by one delegated click listener in the theme `<script>`,
  not by template handlers, because the unpacker swaps `<html>` and re-runs head scripts; the script
  always reads `document.documentElement` fresh for that reason. The template has no `class`
  attributes, so the switch is styled with `data-theme-switch` / `data-theme-set` selectors.
- **Phones:** at <=640px the switch collapses to sun / moon / half-circle icons (CSS masks, with
  `aria-label`s); at <=430px the header "Work with me" is hidden so the header stays one row (the
  hero's "Start a conversation" is right below).
- The SVG loading mark's `stroke` / `fill` attributes became `style` properties, because `var()`
  does not work in SVG presentation attributes.
- **Evidence strip numbers** are `clamp(28px,2.9vw,44px)`, `white-space:nowrap`, in a
  `minmax(min(100%,170px),1fr)` grid. At the old size "215,000+" ran into "49B+"; checked clean at
  1920, 1440, 1180, 900 and 500px.
- **Photo** in the manifest is the cleaned headshot from `social-content/resume/headshot.jpg` (face
  lifted, redness taken out of the whites of the eyes; original kept as `headshot-original.jpg`).
- **Stack:** AI engineering adds direct OpenAI, Claude Platform and Google AI Studio (Gemini) APIs and
  bring-your-own-key, all verified in the Consilo and Variotype code.
- **`og-card.png` redrawn in ink** (1200×630): same layout as before, rendered in headless Chrome from
  an HTML page using the bundle's own Space Grotesk / Instrument Serif / JetBrains Mono, with the
  cleaned headshot. To redo it, rebuild that page (fonts come out of the manifest) and screenshot at
  1200×630; keep `babu.work` drawn into the artwork.
- **`favicon.svg` redrawn:** ink-green tile, paper "BS" as **outlined paths** taken from Space Grotesk
  600 with fontTools, so it no longer depends on the visitor having the font installed (the old SVG
  used `<text>` and fell back to Helvetica). **`apple-touch-icon.png`** (180×180, square; iOS rounds
  it) is new and linked from both heads.

## Custom domain

Live at **babu.work** (registered at GoDaddy, DNS there). `CNAME` holds the bare
domain; the apex has GitHub's four A and four AAAA records, and `www` is a CNAME
to the apex.

Absolute URLs in `index.html` — `canonical`, `og:url`, `og:image` — point at
`babu.work` and must be updated together if the domain ever moves again. The
night drive is a project page on the same host, so it followed automatically to
`babu.work/trivandrum-night-drive/`.

## Known, not fixed

The header CTA ("Work with me") is 37px tall on mobile — still under the 44px
minimum tap target, though close enough to hit reliably. Bumping it is a
one-line `min-height`, but it changes a deliberately proportioned button, so
it belongs in the design source rather than in a patch here.

## Deploying

GitHub Pages serves the `main` branch from `/`. Push to `main` and it goes live
within a minute or two.

## Custom domain

Add a `CNAME` file containing the bare domain, point DNS at GitHub Pages, then
enable **Enforce HTTPS** in Settings → Pages. Update the `og:url`, `canonical`,
and `og:image` URLs in `index.html` to the new domain at the same time.

### 9. Product descriptions follow the marketing pages (13 Nov 2026)

- The Consilo and Variotype card copy, and their `<noscript>` paragraphs, now follow what
  consilo.ai and variotype.com say about themselves. Consilo is "your AI growth team" (social media,
  blog, SEO, PR and lead gen, getting named in ChatGPT, every piece approved first); the AI Council
  and email/calendar agents are no longer mentioned. Variotype is "your AI product designer"
  (studies users, gathers inspiration, several fully coded designs, up to five agents, reviewed for
  brief fit, usability and craft). When either marketing page changes, change these with it, plus
  both résumé cuts and `linkedin-profile.md` in the social-content workspace.
- `Babu-Somasundaram-Resume.pdf` rebuilt with the same wording.

### 10. Kumiban joins Work; Consilo and Variotype copy refreshed (17 Dec 2026)

- **Section 01 is "Three products. All live."** and holds a third card, **Kumiban** (`kumiban.com`), cloned
  from the Variotype card markup (`data-delay="200"`). The grid is `auto-fit, minmax(320px,1fr)`, so it is
  three across on desktop and one column on phones. The `<noscript>` block has a matching paragraph.
- **Kumiban's footer shows v1.16, 935 tests, MCP + REST API and Fair Source**, not commit or merge counts:
  the public repo's history was squashed at release (43 commits from 15 Dec 2026), so a commit count would
  undersell it. The test count is the `it(` / `test(` calls under `test/`, `src/` and `e2e/` in
  `~/OGPLabs/Kumiban` at v1.16.0.
- **Copy follows the live marketing pages again.** Consilo is now "your AI marketing team" (ranks on Google
  and ChatGPT, posts to social, replies to buyers on Reddit and LinkedIn). Variotype is "the multi-model
  design canvas" (Claude, GPT, Gemini and more side by side; keep the best, refine, export code). Kumiban
  uses kumiban.com's "simple board for product teams and their AI agents" line. "My build" lines for
  Consilo and Variotype are unchanged.
- **Résumé rebuilt the same day:** both cuts carry the new copy and a Kumiban block; `linkedin-profile.md`
  matches.

### 11. Principal Engineer & Architect, not Co-Founder (17 Dec 2026)

The OGP Labs agreement is a consulting one, so the site no longer calls Babu its co-founder. Everywhere
the title appeared (both heads' `<title>`, `og:title` and `twitter:title`, the JSON-LD `jobTitle`, the
`<noscript>` intro, the hero eyebrow, the timeline role and the footer) it now reads **Principal Engineer
& Architect**. "Two companies co-founded, one acquired" became "a startup co-founded and acquired" (Upcomer),
the hero says "three live products", and the evidence note says product and design "are led separately
at OGP Labs". Upcomer keeps **Co-Founder & CTO**, its real title.

- `og-card.png` was redrawn to match: eyebrow "Principal Engineer & Architect · OGP Labs", stat line
  "17 years · 3 live AI products · 1 startup acquired · 5M users reached". Built in headless Chrome at
  1200×630 from an HTML page using the bundle's own fonts (extracted from the manifest) and
  `social-content/resume/headshot.jpg`.
- `Babu-Somasundaram-Resume.pdf` is now the `Babu-Somasundaram-Resume-Architect-2026-Portfolio.pdf`
  build (the founder cut, renamed from `…-CoFounder-Architect-2026`).

### 12. Evidence recounted, Kumiban links (17 Dec 2026)

- **Evidence strip** now reads Feb 2026 – 17 Dec 2026: 3 live products, 2,115 merges, 16,000+ tests,
  294,000+ agent turns from 6,040+ prompts, 61B+ tokens. Tests are the *current* suites of all three
  products (Consilo 9,980, Variotype 5,060, Kumiban 977); Consilo's dropped from 13,405 because its
  early-December feature removals deleted their tests. Merges stay Consilo + Variotype. The ledger, the
  method and the per-window figures are in `linkedin-profile.md` in the social-content workspace.
- **Product cards:** Consilo 7,918 commits / 1,322 merges / 9,980 tests / 166,889+ turns; Variotype
  4,584 / 793 / 5,060 / 127,883+; Kumiban v1.18, 977 tests.
- **Kumiban tile** gets a "Fair Source" pill next to "Live" (the row has `margin:-5px 0` so the three
  card titles stay aligned) and a "GitHub ↗" link to `github.com/OGP-Labs/kumiban` (public, FSL-1.1-MIT)
  beside "Visit kumiban.com". "Self-hostable" replaces the duplicate "Fair Source" in its stats line.
  The `<noscript>` paragraph links GitHub too.

### 13. BuyerChatter, four products (17 Dec 2026)

- **Section 01 is "Four products. All live."** BuyerChatter (`buyerchatter.com`, live Dec 2026) is the fourth
  card, cloned from the Variotype card (`data-delay="300"`): copy follows buyerchatter.com's own description;
  stats 118 commits · 25 merges · 159 tests (counted at `origin/main` `c36a2cd`).
- **The card grid is now `minmax(min(100%,460px),1fr)`**, so the four cards sit 2 × 2 on desktop and in one
  column on phones (it was `minmax(320px,1fr)`, which would have wrapped 3 + 1).
- Evidence strip **4** live products; the footnote, hero ("four live products"), timeline point and
  `<noscript>` (new BuyerChatter paragraph) follow. The test headline stays 16,000+ (16,176 with BuyerChatter).
- `og-card.png` stat line now reads "4 live AI products".

## 14. Growth automation and agent skills (17 Dec 2026)

- Stack section regrouped to match the résumés: Architecture & patterns, AI platform, Growth automation
  (SEO · GEO · AEO), Cloud security & compliance, Stack & quality, Leadership.
- Growth automation comes from Consilo's agents (SEO, AI-answer visibility across five AI apps, IndexNow,
  Search Console, social publishing, social listening, CMS publishing, brand/competitor/trend monitoring,
  PR, newsletter and influencer agents) and BuyerChatter. Each item was checked in the code.
- AI platform adds batch inference, Claude Managed Agents, agent memory and context compaction, run tracing,
  grounded citations, pause states and xAI (Grok) among the direct model APIs.
- "Image & video generation" removed.

## 15. Evidence covers all four products (17 Dec 2026)

- Merges 2,198 and commits 13,198 now include Kumiban (576 commits, 57 merges: private `kumiban-dev`
  history plus the public repo after its release snapshot) and BuyerChatter (120, 26).
- Usage adds BuyerChatter's transcripts: 6,200+ prompts, 298,000+ agent turns, 62B+ tokens. Kumiban's
  transcripts are not on this Mac, and the footnote says so.
- Later the same day: "Growth automation (SEO · GEO · AEO)" became **Integrations & automation**, phrased
  as systems built (agent pipelines, metered APIs, OAuth integrations, CMS and social publishing) and moved
  below Stack, so architecture and engineering lead.

## 16. Engineering-first product cards (17 Dec 2026)

Each product card now opens with **What I engineered** (larger, full sentences) and puts **The product**
second, smaller. The noscript fallback, the résumé product blocks and the LinkedIn experience entry follow
the same order. Standing rule: engineering and architecture lead; product features never do.

## 17. Evidence recounted (27 Dec 2026)

- **Evidence strip:** 2,268 merges, 15,000+ tests, 305,000+ agent turns from 6,300+ prompts, 63B+ tokens
  (`data-count` targets match). Tests went down because Consilo's SEO & GEO pivot (18 Dec) retired four
  agents and their tests (9,980 → 8,668).
- **Product cards:** Consilo 8,184 commits / 1,339 merges / 8,668 tests / 173,994+ turns; Variotype
  4,642 / 806 / 5,169 / 128,502+; Kumiban 705 / 96 / 1,228; BuyerChatter 122 / 27 / 159.
- Ledger and method: `linkedin-profile.md` in the social-content workspace.
