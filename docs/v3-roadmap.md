# v3 roadmap — React islands on a Vite pipeline

> **Historical plan.** The v3 work described here has shipped (v3.0.0 and later; see
> [`package.json`](../package.json) and [`CHANGELOG.md`](../CHANGELOG.md) for the current
> version). The branch model, phase checklist and "main is frozen" notes below describe
> the build-out, not the current workflow. For current commands see
> [README.md](../README.md) and [release-checklist.md](release-checklist.md).

Companion to [ADR 0001](adr/0001-v3-react-islands-and-vite.md). This file is the working plan:
branches, deliverables, gates.

## Branch model (historical)

| Branch | Role at the time |
| --- | --- |
| `main` | Frozen until the v3 release was approved; v2.1.5 was the deployable release. `main` is now the released line. |
| `v3-dev` | Integration branch during the build-out. |
| `v3/<phase>-<slug>` | One phase or one island per branch, PR'd into `v3-dev`. |

Naming note: `v3-dev/<slug>` is impossible — git cannot keep `refs/heads/v3-dev` and
`refs/heads/v3-dev/<slug>` at the same time. Phase branches use the `v3/` prefix instead.

Flow per phase: branch from `v3-dev` → implement → `yarn verify` locally → PR into `v3-dev`
→ CI green → squash merge → delete branch. `v3-dev` is never force-pushed.

## Phases

| # | Branch | Deliverable | Gate | Est. |
| --- | --- | --- | --- | --- |
| 0 | `v3/phase-0-baseline` | Local Ghost compose, golden HTML fixtures per context, GScan+build+zip CI | Fixtures reproducible on demand; CI red on a deliberate GScan break | 0.5 d |
| 1 | `v3/phase-1-vite-pipeline` | Vite replaces gulp; Tailwind v4; manifest partials; `assets/built/**` uncommitted; `{{body_class}}`/`{{post_class}}` added; members form value fixed; gulp deleted | HTML fixture diff limited to asset URLs; GScan fatal-clean; zip contents asserted | 1–1.5 d |
| 2 | `v3/phase-2-island-runtime` | `islands.jsx` registry (unknown-name + double-mount guards), lazy mount, `partials/island-config.hbs` (`{{json}}` + translated island strings), island CSS/mount conventions | No-island page ships zero React bytes; console clean | 0.5 d |
| 3a | `v3/phase-3-mobile-menu` | `MobileMenu` island + CSS-only fallback; old toggle deleted from `assets/js/main.js` | Menu opens with JS off; keyboard operable | 0.5 d |
| 3b | `v3/phase-3-toc` | `TableOfContents` island; tocbot CDN, inline init, `setTimeout` and `tocbot.css` removed | No third-party request on post pages; sidebar intact with JS off | 0.5–1 d |
| 3c | `v3/phase-3-share` | `ShareButtons` island (Web Share API + clipboard + toast); inline `onclick`/`alert()` removed | Plain share links work with JS off; no `alert()` anywhere | 0.5 d |
| — | *measured so far* | `MobileMenu` vanilla **0.47 kB gzip**; `ReadingProgress` (1st React island) **69.47 kB gzip** incl. framework; `TableOfContents` (2nd React island) **+1.42 kB gzip**, `ShareButtons` (3rd) **+0.93 kB gzip**; `CodeBlocks` (vanilla) **0.34 kB gzip** plus Prism in its own 22.17 kB gzip chunk, fetched only where code exists. Entry chunk 5.0 kB with no framework. This is the data for the Preact question in D4 |
| 3d | `v3/phase-3-code-blocks` | Prism from npm, dynamically imported on post pages only (vendored bundle deleted); `CodeBlocks` island for copy/language affordances | Post-page budget respected; code visible with JS off | 0.5–1 d |
| 4a | `v3/phase-4-template-correctness` | `@page.show_title_and_feature_image`, dead `{{#is "page"}}` branch, per-locale `lang`, standalone `error.hbs`, undefined `sticky-top`/`feature-image-wrapper` | Every context renders; `/es/` and `/br/` posts emit correct `lang` | 0.5–1 d |
| 4b | `v3/phase-4-locale-dedupe` | One shared shell/card/hero/author partial parameterised by `locale`; route-referenced filenames kept as thin wrappers; custom templates audited | Fixture diff per locale clean; GScan clean; no Admin routing change required | 1 d |
| 5a | `v3/phase-5-fonts-icons` | Self-hosted Inter + Roboto Mono, Font Awesome replaced by an SVG sprite / tree-shaken imports | Zero CDN requests; Lighthouse ≥ target | 0.5 d |
| 5b | `v3/phase-5-theming` | Palette → `@theme` tokens, `ThemeToggle` island behind `theme_toggle`, no-FOUC head script | Contrast unchanged in dark; toggle persists; dropable without blocking v3 | 0.5–1 d |
| 6 | `v3/phase-6-release-prep` | README, deploy workflow (Yarn frozen install, archive packaging), zip/verify scripts, `v3.0.0` changelog entry | Full release checklist passes; **then** ask before PR `v3-dev` → `main` | 0.5 d |

≈ 7–9 focused days. Phases 3a–3d, 4a–4b and 5a–5b are independent branches and can be worked in
any order once Phase 2 lands.

## Phase 4 notes

### Per-locale `lang` — investigated, not solvable at the layout level

A post that carries a locale tag but no locale template renders through `post.hbs` →
`default.hbs`, which can only emit the one site locale. Three approaches were tested
against a real Ghost 6.67 instance and all fail, for the same underlying reason: **a
layout cannot see the post context.**

| Approach | Result |
| --- | --- |
| `{{#has tag="es"}}` directly in the layout | always false |
| `{{#has}}` wrapped in `{{#post}}` in the layout | always false — `#post` yields nothing in a layout |
| `{{#contentFor "lang"}}` in `post.hbs` + `{{{block "lang"}}}` in the layout | the content **does** reach the layout, but it is evaluated **in the layout's context**, so the tag test inside it is false again |

One useful thing came out of it: `{{#block "lang"}}default{{/block}}` **does** render its
body when no `contentFor` is supplied, so a layout can define a fallback for a block.

The remedy is the documented one and what the site already does: locale shells for
collections (`default-es.hbs`, `default-br.hbs`) and a locale custom template for
individual posts (23 of 26 posts use `custom-es`). `README.md` now states that a post in
a locale collection must be assigned the locale template, otherwise it renders with the
site locale.

> **Update (3.2.1):** the Portuguese counterpart, `custom-br.hbs`, now exists. It is still
> an editor-selected custom template; it does not apply to a post automatically.

### What a partial argument can and cannot do (measured, Phase 4b)

The Phase 4b goal was one shared partial per component, parameterised by `locale`. That
works only at scopes where a partial hash argument survives, and it does not survive
every block:

| Where the argument is read | Visible? |
| --- | --- |
| The partial's own top level | yes |
| Inside `{{#is}}`, `{{#if}}` (helpers that do not change context) | yes |
| Inside `{{#post}}`, `{{#get}}`, `{{#foreach}}` (context-changing) | **no** — silently empty, so the fallback branch is taken |
| `{{#has tag="x"}}` as a locale test | **no** — it matches only the *primary* tag, and a locale tag is secondary by convention |

Both were verified against a real Ghost 6.67 with markers rendered into the page. The
silent part is what matters: a dropped argument does not error, it just renders the
default language.

So `locale` is passed as a **literal at each call site** where the surrounding block
would drop a variable, and components keep a per-locale variant only where a locale
string sits inside such a block — `featured-hero` (×3, its label/date/reading time live
inside `{{#get}}` + `{{#foreach}}`) and `author-box` (×2, inside `{{#foreach authors}}`).
Everything else is one partial plus one-line wrappers.

Result for Phase 4b: **793 lines across 18 templates → 533 across 16, of which 11 are
one- to two-line wrappers.** The goldens' tag sequences are byte-identical before and
after, which is the evidence that the refactor changed no markup.

## Phase 5 notes

### The last two third-party dependencies, and what replacing them cost

Fonts (Inter, Roboto Mono) and icons (Font Awesome) were the only off-site requests the
theme made. Both are local now.

| | Before | After |
| --- | --- | --- |
| Fonts | 2 stylesheets + 2 preconnects to `fonts.googleapis.com` / `fonts.gstatic.com` | 262 kB of woff2 in the theme, latin + latin-ext, 4 `@font-face` rules |
| Icons | Font Awesome's full stylesheet from cdnjs (~100 kB) plus its webfonts | ~16 kB of inline SVG covering exactly the twenty glyphs used |
| Requests to other origins | 3 stylesheets, 2 preconnects, N webfont files | 0 |

Neither is fetched at build time: `scripts/sync-fonts.mjs` and `scripts/sync-icons.mjs`
download once and write committed files, so builds stay offline and reproducible. Licence
texts are fetched alongside and committed.

Three things this phase caught that are worth remembering:

- **Tailwind's preflight makes `<svg>` a block element** (`display: block`), so an inline
  icon sitting in a line of text breaks the line. Every icon carries `inline-block` plus
  `align-[-0.125em]`, which is Font Awesome's own vertical alignment.
- **Replacing an element class-by-class loses classes.** The first pass rewrote 47 call
  sites and silently dropped `hidden` and `group-open:inline` from the mobile menu's close
  button, which would have left it visible next to the open/close toggle.
- **The CSS coverage guard cannot see a class inside a JSX ternary.** Two Font Awesome
  classes survived in `ShareButtons.jsx` for exactly that reason, which is why
  `tests/no-third-party.test.mjs` now greps templates *and* island source for them.

Not done, deliberately: preloading the fonts. They are referenced from the theme's own
hashed CSS with `font-display: swap`, which is one request behind the stylesheet that
already blocks first paint; a `<link rel="preload">` would need the hashed filename
exposed through the manifest bridge, and is worth doing only with a real measurement.

### The gate was blind to error-level findings (found in production, fixed)

Ghost logged this while booting the theme:

```
WARN The currently active theme "sredevopsorg-ghost-theme" has errors, but will still work.
  GS001-DEPR-LANG   partials/shell.hbs   {{lang}}
  GS080-NO-EMPTY-TRANSLATIONS  error.hbs  {{t}}
```

Both were mine, and both had passed `yarn verify` for five phases:

- a partial argument named `lang` (`{{> "shell" lang="es"}}`) reads as the removed
  `{{lang}}` helper — the argument is now `documentLang`;
- the *comment* in error.hbs listed the helpers it avoids, and the rule scans comments,
  so the literal `{{t}}` in prose counted as an empty translation.

Cause: the gate ran `gscan --fatal`, and **`--fatal` only fails on fatal issues.** On a
theme with these two errors, `gscan --fatal .` exits 0 while plain `gscan .` exits 1.
The flag reads like a strictness switch and is the opposite of one.

The gate now runs plain `gscan` (pinned in devDependencies, so CI and local runs agree)
and was verified to exit 1 when `{{lang}}` is reintroduced. Note also that gscan's
*programmatic* API returned zero errors for the same theme with every `checkVersion` —
only the CLI reproduced Ghost's own validation, so the CLI is what the gate uses.

### Phase 5b: a second palette, and what it took

The theme was dark-only by accident rather than choice: `<html class="dark">` was
hardcoded and the markup named colours after their appearance — `text-white`,
`text-gray-400`, `bg-gray-800`, `border-gray-700` — next to a few `dark-*` tokens from
v2. A second palette was a naming problem, not a CSS one.

What changed:

- **18 distinct colour utility names became 9 semantic tokens** (`surface`, `raised`,
  `subtle`, `border-subtle`, `border-strong`, `strong`, `body`, `muted`, `subtle-text`,
  plus `inverse`/`on-inverse` for the social buttons), across ~200 replacements in 24
  files. Hardcoded hexes (`bg-[#0d0e11]/80`) went the same way.
- **One definition per token**, `light-dark(<light>, <dark>)`, with `color-scheme` from
  `data-theme` or the OS. No duplicated light block, no media query, and the OS
  preference cannot drift from the explicit choice.
- **The only inline script in the theme** (~300 bytes, in `<head>`) applies a stored
  choice before the first paint. It is inline because a deferred module runs after the
  paint this exists to prevent.
- **A vanilla toggle island** with both icons server-rendered and swapped in CSS, so the
  control is correct and labelled with JavaScript disabled.

Two things came out of testing rather than review:

- the island originally *re-derived* the theme on every read, so with storage blocked
  (private mode) it fell back to the system preference after each click — the toggle
  moved one way and could never come back. It now tracks the applied theme, and
  `tests/theme-toggle.test.mjs` pins the round trip;
- a `dark` class the island also set was dead code that the CSS-coverage guard flagged;
  removed, since `data-theme` and `color-scheme` are what the palette reads.

**Unverified:** the light palette's contrast. There is no browser in this repository, so
the values need a human look — recorded here rather than assumed.

## Phase 6 notes — production audit, dark default, and the locale fixes

v3 was deployed to <https://www.sredevops.org/> and audited against the live site. The audit
is the source of the work below; the measurements are recorded because they are the reason
each fix looks the way it does.

### The live site is v3-dev, exactly

Deploying is a manual `workflow_dispatch` of `deploy-theme`, which ran on `v3/deploy-archive`
(`a5bfb55`). That commit is content-identical to `v3-dev` HEAD, and a local rebuild produced
byte-identical asset hashes (`index-ByNK2Yzm.js`, `index-DqLgj5_n.css`), so "what is live" is
pinned to a commit rather than to a feeling. Both contexts the goldens could not cover were
checked there instead:

- **`page.hbs`** renders on all six default pages, so the `@page.show_title_and_feature_image`
  toggle works;
- **`/br/`** renders with `lang="pt"`, 14 posts and working pagination — the locale shell is
  genuinely reached, not shadowed by `tag.hbs`.

Ghost reports no per-post locale: `posts.locale` is `NULL` for all 207 posts, and
`{{t}}` is documented as rendering the *site* language, which is what `settings.locale = "en"`
gives. That is the root of the next two items and it is not fixable in a theme.

### Dark is the default now

`:root { color-scheme: dark }`. See [ADR 0002](adr/0002-theming-semantic-tokens.md) for the
amendment and why "follow the operating system" was never actually chosen.

### Island UI followed the site language, not the page's

On a Spanish post, `<html lang="es">` sat above English island chrome: the ToC heading read
"Table of Contents", the share buttons said "Share"/"Copy link"/"Link copied!", the mobile
menu's labels said "Open menu", the theme toggle said "Toggle theme", and the code blocks'
copy button said "Copy". `locales/es.json` and `locales/pt.json` already contained **every one
of those strings**; nothing was selecting them.

The cause is that `partials/island-config.hbs` is reached from `partials/head.hbs` ←
`partials/shell.hbs`, and a layout cannot see page context, so `{{t}}` fell back to the site
language. Fixed by threading the content locale down from the shell — the one level that knows
it — and writing the strings per locale in `island-config.hbs` and the new
`partials/theme-toggle.hbs`. The two vocabularies are named explicitly, because they differ:

| | value | who sets it |
| --- | --- | --- |
| `documentLang` | `es`, `pt` (BCP-47, for `<html lang>`) | `default-es.hbs`, `default-br.hbs` |
| `locale` | `es`, `br`, `en` (the layouts' existing key) | same two files, plus `custom-es.hbs` |

**Not fixed, and deliberately:** the *server-rendered* chrome still speaks the site language —
"Search", "Sign in", pagination, the sidebar's subscribe form, `error-404.hbs`. That is ~30
strings across 10 partials, and unlike the island strings it is not mechanical: it is a
question about which language a trilingual site's interface should speak, and Ghost supports
exactly one. The options are to localise each of those partials the same way (large, and it
duplicates `locales/*.json` into templates), or to set the site language to Spanish and accept
Spanish chrome on the English posts. **This needs a decision before it is worth doing.**

### A page could not declare its own language

`page.hbs` extended `default`, so every page was `lang="en"` — including
`/que-es-sredevops/`, whose title is *"Quiénes somos"*. A layout cannot read the page's tags
(the Phase 4 measurement above), so there is no automatic route: the page's language has to be
chosen by *which layout the template extends*. Added `custom-page-es.hbs` →
`default-es.hbs`, with the shared body in `partials/page-body.hbs`, mirroring `custom-es.hbs`
for posts.

**Requires one admin step:** select Template → `page-es` on each Spanish page. Nothing selects
it automatically, and until it is selected that page keeps declaring `lang="en"`.

### Post cards did not declare their language

`/` has no filter in `routes.yaml`, so it is a mixed feed — 11 Spanish posts and 1 English
under `<html lang="en">`, with no per-post language. Screen readers had no way to switch
voice. `partials/post-card.hbs` now emits `lang` from the post's own URL prefix
(`{{#match url "~" "/es/"}}`), which is the locale collection's permalink — the authoritative
answer, where the `locale` argument cannot be, because on that feed it is the *page's* `en`.
The tag route is unavailable: the locale tag is secondary on every post, and `{{#has}}`
matches the primary tag only (Phase 4b).

### Three Ghost/Handlebars traps measured this phase

1. **`{{#page}}` drops partial hash arguments**, exactly like `{{#post}}`/`{{#get}}`/`{{#foreach}}`.
   `page-body.hbs` first passed `locale="es"` and matched on it *inside* `{{#page}}`; the page
   rendered `data-prismjs-copy="Copy"` — English, silently. The element now opens `{{#page}}`
   inside itself so the match stays at the partial's top level.
2. **`{{#if body_class}}` is always false.** In a condition position Handlebars resolves a bare
   name against the context rather than calling the helper, so this form silently dropped
   *every* context class — `post-template`, `tag-*`, `paged` — and the fixture diff caught it.
   The helper needs a subexpression, `(body_class)`.
3. **`(body_class)` is a truthy SafeString even where its value is empty** (the error context),
   so `{{#if (body_class)}}` is true there too and left the stray leading space it was meant to
   remove. Comparing the value — `{{#match (body_class) "!=" ""}}` — is what distinguishes the
   two cases.

Also fixed: `scripts/fixtures.mjs diff` compared `golden/` against `current/` without
regenerating it, so `capture` followed straight by `diff` reported **"All fixtures match"**
against two stale captures — a green that no template change could break. It now refuses to
compare when `raw/` is newer than `current/`.

## Island contract (applies to every Phase 3 branch)

Implemented in Phase 2 by `assets/js/islands.js` (runtime) and
`assets/js/lib/theme-config.js` (config). How it works:

| Piece | Rule |
| --- | --- |
| Mount point | `<div data-island="Name" data-…>` inside `{{{body}}}`; never `document.body` |
| Island module | `assets/js/islands/<Name>.{js,jsx}`; key in the registry must equal `data-island` |
| Mode | `mount(element, props)` when the island owns dynamic UI (framework renders into an empty element) · `enhance(element, props)` when it only augments server markup (no framework loaded at all; the element keeps its children). Return a cleanup function when listeners are added |
| Framework | Owned by the island module, never by the runtime. Choose per island: React when it owns stateful UI, vanilla when it is DOM augmentation — `MobileMenu` is 0.47 kB gzip vanilla, the React runtime alone is ~69 kB gzip |
| Code splitting | The registry holds `() => import(...)` thunks, so the island chunk (and the framework it pulls in) is fetched only where a mount point exists. React is **never** in the entry chunk — `yarn test:bundle` fails if it is |
| Lazy islands | Add `data-island-lazy` to defer even the import until the element nears the viewport |
| Props | The mount element's `dataset`; read rendered markup from the DOM (`data-target`) rather than passing content through attributes |
| Strings | `{{json}}` block from `partials/island-config.hbs`, read via `t(key)`; flat keys, English fallbacks in `theme-config.js` |
| Styles | Tailwind classes written in the component (`assets/js/**` is an `@source` glob), guarded by `yarn test:classes` |
| Failure | Unknown name, missing `mount` export or a throwing import logs and marks the element `data-island-state="unknown|failed"`; the page and other islands are unaffected |

- Mount point: `<div data-island="Name" data-…>` inside `{{{body}}}`; never `document.body`.
- The registry logs and skips unknown island names — a template typo must not break every page.
- Mount below-the-fold islands lazily (`IntersectionObserver` + `await import()`), reserve space
  to avoid CLS, and never render content React owns.
- Data: DOM first, data attributes for scalars, `{{json}}` script block only when the DOM does
  not expose it. Never `{{{…}}}` into a `<script>` body.
- Islands must not swallow `data-portal`, `data-members-form` or `data-ghost-search` clicks.

## Budgets (enforced in CI)

| Metric | Target |
| --- | --- |
| JS, non-post pages | ≤ 25 kB gzip |
| JS, post pages | ≤ 45 kB gzip |
| CSS | ≤ 20 kB gzip |
| Third-party render-blocking requests | 0 |
| CLS | < 0.02 |

## Verification stack

1. **GScan** — `yarn test:ci` (plain gscan; baseline is clean, keep it clean). Do not add
   `--fatal`: it only fails on fatal issues, so error-level findings pass.
1b. **Class coverage** — `yarn test:classes`: every class used in a template or in `assets/js`
   must have a rule in `assets/built/**` + `assets/vendor/**`. This is the guard against
   Tailwind's silent failure mode, where a renamed utility simply emits no CSS.
1c. **Bundle smoke test** — `yarn test:bundle`: the built entry is evaluated in a stubbed DOM;
   it must load without throwing and register its hooks. Catches bundle-semantics regressions
   that no HTML diff can see.
1d. **Island behaviour** — `yarn test:unit` (node:test, no dependencies): DOM-level behaviour
   of `enhance` islands, e.g. Escape/outside-click/breakpoint handling in `MobileMenu`.
   Two documented limits of the class guard: `--css` directory scans are **not** recursive, so
   pass every output directory explicitly (`--css assets/built --css assets/vendor`); and a
   class whose name starts with a digit (`2xl:grid-cols-2`) is not decoded from Tailwind's
   hex-escape form, so it fails loudly rather than silently. Neither exists in the theme today.
2. **Golden HTML fixtures** — one file per context (home, `/page/2/`, post, page, tag, author,
   `/es/…`, `/br/…`, 404, members) captured from the local Ghost container; Phase 1+ diffs must
   show asset-URL changes only.
3. **Playwright** — per context: content present with JS disabled; every `[data-island]`
   non-empty with JS enabled; no console errors; no `[islands] unknown island` warnings.
4. **Zip assertion** — the package contains `assets/built/**`, `partials/**`, `*.hbs`,
   `package.json`, `locales/**`, and contains no `node_modules/`, `lib/`, `scripts/`, `tests/`,
   source assets or docs.
5. **Lighthouse** — ≥ 90 performance, ≥ 95 accessibility, 100 SEO, in all three locales.

## Settings policy

Never rename `show_search` or `show_login` (renaming drops the stored value — breaking change).
Append only, with `snake_case` keys and ≤ 20 total: `development_mode`, `reading_progress`,
`content_api_key` (text; Content API keys are public/read-only), `theme_toggle`.

## Historical release checklist (Phase 6, retained for context)

Current procedure: [release-checklist.md](release-checklist.md).

- [ ] Release branch GScan-clean and all fixtures reviewed.
- [ ] Budgets met; Lighthouse targets met in en/es/pt.
- [ ] Local Ghost 6 install from the built zip renders every context.
- [ ] Deploy workflow uses `yarn install --frozen-lockfile` and `scripts/package-theme.mjs`
      (no `npm ci` or hand-maintained exclude list).
- [ ] `routes.yaml` drift checked against production Admin (routing is not deployed by CI).
- [ ] Version tagged; the previous `/dist` archive retained as the rollback artifact.
- [ ] **Ask before** merging the release branch into `main`.
