# Changelog

## 5.0.0

Text-to-speech has been removed from the theme and this repository. Posts are plain
articles again: no audio player, no theme settings, and no synthesis pipeline.

**This is a major release because the feature is gone.** Ghost tolerates the removed
settings and the old post markers, so the theme installs normally, but anything that
relied on article audio stops getting it.

### Removed

- **The post audio player.** The `TtsPlayer` island is gone, along with its playback,
  speed, skip, seek, and MP3-download controls.
- **The `tts_enabled`, `tts_api_key`, and `tts_audio_host` theme settings.** Values
  already stored in Ghost are ignored and can be cleared in Ghost Admin.
- **The `deploy/tts-audio/` pipeline**, its GitHub Actions workflow, the audio ADR, and
  the audio documentation. The theme no longer reads the `<meta name="sredevops:tts">`
  marker.

### Upgrade

1. Install the theme as usual.
2. Posts that still carry a `<meta name="sredevops:tts">` line in their code injection
   are unaffected because the theme ignores it. Remove the line by hand if you want
   clean post HTML.
3. If you deployed the audio pipeline, remove its Kubernetes resources, storage bucket,
   DNS record, and Ghost webhook separately. Deleting it from this repository does not
   tear down running infrastructure.

## 4.0.0

Post audio no longer runs in the reader's browser. Each article is spoken once, by an
open-weight model running server-side, stored as a single MP3 and streamed from
`audio.sredevops.org`. Listening is free for the publication, costs nothing per reader,
seeks natively and can be downloaded without generating anything.

**This is a major release because the upgrade is not drop-in.** The pipeline lives outside
the theme (`deploy/tts-audio/`) and has to exist before posts get pre-generated audio. A
post that has no audio yet plays exactly as it did in 3.8.x, so nothing breaks — but that
path still bills the Google Cloud key per listener, and it is now the *fallback*, not the
normal one.

### Added

- **Pre-generated audio, streamed from GCS.** A post carries a `<meta name="sredevops:tts">`
  marker in its code injection; the player reads it and plays the stored MP3, so seeking
  is native, the duration is exact, and **Download MP3** is a link to the same file rather
  than a second synthesis. With a marker present the player needs **no API key at all**.
- **`tts_audio_host` setting** (default `https://audio.sredevops.org`) — the origin
  pre-generated audio is served from. Clear it to disable streaming and fall back.
  Append-only, like every other setting; existing values are untouched.
- **`deploy/tts-audio/`** — the synthesis pipeline: a Ghost webhook receiver and a
  Kubernetes Job that speak each post with
  [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0), encode one tagged
  MP3 with ffmpeg, upload it to GCS and write the marker. Kubernetes manifests, a GHCR
  image build, a backfill job and a runbook are included. Not part of the theme package.

### Changed

- **The Cloud TTS player is the fallback now.** Posts with no usable marker — a new post
  between publishing and the job finishing, a deleted object, a marker naming a host the
  theme does not trust — still use the browser-direct Cloud TTS path from 3.8.x,
  unchanged. `tts_api_key` still works and is still public; leaving it empty is now fine
  once the archive has audio.
- **`tts_api_key`'s description** now says it is the fallback key. The key itself is
  unchanged and nothing needs re-entering.
- **The player strings** are reworded where the old text no longer applied
  ("Audio unavailable for this article" instead of a message about adding a Google key),
  and a loading state was added for the network fetch of the pre-generated file.

### Upgrade

1. Keep the theme upgrade: with no markers anywhere, every post plays as before.
2. To get pre-generated audio, deploy `deploy/tts-audio/` following its README — GCS
   bucket, Cloudflare DNS, Ghost integration and webhook, service-account key, then
   `make deploy` and `make backfill`.
3. Once posts carry markers, `tts_api_key` can be cleared in Ghost Admin.

## 3.8.1

The player's text buttons became icons: play/pause, back, forward, stop and download are
inline SVG with the accessible name moved to `aria-label`, so screen readers still
announce the translated action and the controls are square 32px targets. No settings
change.

## 3.8.0

The post text-to-speech player gets a timebar, skip controls and a one-click MP3
download, and reads in the Leda voice. No settings change, unless `tts_api_key` is still
empty — see 3.7.0 below for the one-time setup.

### Added

- **A timebar, skip controls and an MP3 download.** The player has back/forward 10 s
  buttons, a seek bar spanning the whole article with elapsed and remaining time, and a
  **Download MP3** button that saves the article as one `<slug>-<lang>.mp3` file. Parts
  already generated for playback are reused and the rest are generated on click, so a
  download is billed like one uninterrupted listen. New control labels are translated in
  `en`, `es` and `pt`.

### Changed

- **Posts are read with the Leda voice** — `en-US-Chirp3-HD-Leda`, `es-US-Chirp3-HD-Leda`
  and `pt-BR-Chirp3-HD-Leda`. No setting changes; a mount point with `data-voice` still
  overrides the name.

## 3.7.0

Posts can be listened to. Upgrading needs one step: paste a Google Cloud Text-to-Speech
API key into `tts_api_key` (see the README's *Setup* section). Until then each post shows
a disabled "text-to-speech unavailable" button, and nothing else changes.

### Added

- **A text-to-speech player on posts.** Each post reads its own article aloud with a
  Google Cloud Chirp 3: HD voice (Kore), synthesised in the reader's browser. It skips
  code blocks and tables, offers play/pause, stop and 0.5×–2× speed, and is controlled by
  the `tts_enabled` and `tts_api_key` settings. Pages do not get a player.

## 3.6.0

The featured post could be displayed twice on a home page; it cannot any more. Upgrading
needs no content, route or settings change, unless you used `featured_tag` or
`featured_only` (see Removed).

### Fixed

- **The featured post no longer appears twice on a home page.** The hero used to be
  fetched with a separate query while the grid below looped the page's posts, so the same
  post could render as both the big hero and a card. The hero is now the channel's first
  post and the grid starts with the second one, so a post can only appear once. Home
  pages show `posts_per_page - 1` cards for that reason.

### Changed

- **The hero is the newest post of the channel.** Ghost's *Featured* flag no longer moves
  a post to the hero: promoting a flagged post from further down the list would take a
  card out of the grid.
- **English home pages use the English hero wording** (`/en/`), while `/` keeps the mixed
  feed; `/es/` and `/br/` keep their Spanish and Portuguese label, date and reading-time
  formats. The language filter of each home page is unchanged and still comes from
  `routes.yaml`.

### Removed

- **The `featured_only` and `featured_tag` theme settings.** There is no separate hero
  query left to filter. Sites that used `featured_tag` to pin a tag to the hero now get
  the newest post of the channel instead; no content or route changes are needed.

## 3.5.2

### Changed

- **Code blocks follow the article's type scale.** Block code uses the body size with a
  tighter line-height, and inline code inherits the size of the text around it instead of
  being pinned to 16px — so `<code>` inside a small table cell or a caption no longer
  renders larger than its row.
- **Only the code scrolls inside the macOS-style window.** The traffic-light header is now
  painted as background layers on the block, so it stays in place when a long line scrolls
  horizontally instead of sliding away with the code.

### Fixed

- **The language label and copy button are visible again.** The window header used to paint
  over Prism's toolbar; the label and button now sit in the header and remain clickable
  while the code scrolls beneath them.

### Removed

- **Line numbers on code blocks.** The Prism line-numbers plugin, the gutter styling and the
  test that added the `line-numbers` class were removed.

## 3.5.1

### Removed

- **Security feed widget.** The `SecFeed` island, its model, the `sec-feed` partial, the
  `page-secfeed.hbs` template, the `sec_feed_api_url` and `sec_feed_items` theme settings,
  the related translation strings and the ADR were removed. Sites that enabled the feed
  lose the widget; no content, route or other setting changes are needed.

## 3.5.0

### Added

- **Collapsible table of contents on mobile.** Posts show a collapsible TOC above the
  content on small screens, while desktop keeps the sticky sidebar TOC. Adds Collapse and
  Expand strings in `en`, `es` and `pt`; no configuration is needed.

## 3.4.1

### Changed

- **Version-only release.** No functional changes.

## 3.4.0

### Fixed

- **The post table of contents could render twice.** On some loads React committed the
  final `<nav>` beside the earlier empty render, producing two TOC cards, a duplicate
  `toc-title` id and two scroll-spy listeners. The island now collects its headings during
  render, reuses one React root per container through a WeakMap root store, and owns one
  scroll-spy pair per mount element; the runtime also enforces one mount per element.
- **Share buttons did not render on posts.** The ShareButtons mount point is laid out with
  `display: contents` and therefore generates no box, so the lazy `IntersectionObserver`
  never reported it as intersecting. The runtime now observes the mount point's parent when
  the mount point has no box, and the copy-link and native-share controls appear.

## 3.3.1

### Changed

- **Maintenance release.** GScan 6.7.0 for the validation gate and regenerated manifest
  partials; no user-facing changes.

## 3.3.0

### Changed

- **Dependency updates.** `@vitejs/plugin-react` 6, React 19.3.1 and the CodeQL workflow
  actions; no theme behavior changes.

## 3.2.2

### Fixed

- **The home page hero is no longer filtered by language.** `/` is the unfiltered mixed
  feed, but its featured card was queried with `featured:true+tag:en`, so it could only ever
  show an English post while the post grid below it mixed every locale. The root hero now
  uses the existing `featured_only` / `featured_tag` settings without a language tag — it
  shows the newest featured post wherever it was published — while `/en/`, `/es/` and
  `/br/` keep their `tag:<locale>` and render exactly as before. No content, route or
  setting change is required.

## 3.2.1

### Added

- **Portuguese post template** — `custom-br.hbs` mirrors `custom-es.hbs` and renders
  `post-layout` with `locale="br"`. It is an editor-selected custom template, like the
  Spanish one: a Portuguese post still needs its Template setting changed to `custom-br`
  before it declares `<html lang="pt">`.
- **Package scripts and metadata** — `test` (alias for `verify`), `test:gscan`,
  `sync:fonts`, `sync:icons` and `ghost:logs`; a pinned
  `packageManager: yarn@1.22.22`; homepage/docs/keywords metadata; and Homepage grouping
  for the featured-hero settings.
- **Regression tests** for the locale template wrappers and for explicit `.js` Prism
  import specifiers.

### Changed

- **Vite 8 / Rolldown** replaces Vite 7. The build config now uses
  `build.rolldownOptions`, and the generated manifest partials were regenerated for the
  new content hashes. `@vitejs/plugin-react` 5.2 already supports Vite 8.
- **README and supporting docs** now describe the real architecture: root `/` is an
  unfiltered mixed feed, `hash-*` tags are legacy and not required, locale posts need
  `custom-es`/`custom-br` selected in the editor, and the release archive is built with
  `yarn package`.

### Fixed

- **Prism component imports** now carry explicit `.js` extensions, so the specifiers
  resolve under Node's ESM resolver as well as Vite's. The unit suite no longer emits a
  module-resolution warning.
- **Packaging keeps previous archives.** `scripts/package-theme.mjs` removes only the
  target version's zip instead of deleting all of `dist/`, so the previous release remains
  available for rollback.
- **Removed the dead ESLint pre-commit hook.** The repository has no ESLint dependency or
  configuration; the hook only produced a false sense of a lint gate.

## 3.2.0

### Added

- **Featured hero filtering** — two theme settings, `featured_tag` (text) and `featured_only`
  (boolean, default on), let an editor choose the hero post on every channel collection by a
  custom tag and/or drop the `featured` requirement. The custom tag is **ANDed onto** the
  collection's language tag (`featured:true+tag:es+tag:news`), never substituted for it, so a
  channel still cannot render another locale's post; the defaults produce the previous filter
  exactly. All four combinations are assembled in the new
  `partials/featured-hero-locale.hbs`, which also removes the duplicated locale `{{#match}}`
  chain from `partials/featured-row.hbs`. See
  [README](README.md#featured-hero-filtering) and
  [docs/adr/0004](docs/adr/0004-featured-hero-filter.md).

### Changed

- **The local development stack is environment-driven.** `docker-compose.dev.yml` now runs
  the MySQL-backed image the deployment uses and reads `THEME_PATH` / `GHOST_DATA_PATH` from
  `.env`; copy `.env.example` to `.env` and set both to absolute paths. Nothing in the theme
  package changes — this only affects contributors running Ghost locally.

### Fixed

- **"Related content" was always empty on English posts.** The three locale branches build
  their NQL filter with `concat`, but the primary tag slug was written inside the string
  argument (`"+tags:[{{primary_tag.slug}}]"`), and `concat` does not interpolate a literal —
  NQL received the token `{{primary_tag.slug}}`, which matches nothing. The Spanish branch
  only looked populated because its bracket OR also matched every `es` post; the English
  branch has no locale tag in the bracket, so it rendered an empty section. The slug is now a
  separate `concat` argument, and `tests/related-content.test.mjs` pins the shape. See
  [partials/post-layout.hbs](partials/post-layout.hbs).

## 3.1.1

### Security

- **Bumped the transitive `handlebars` dependency to 4.7.10** to fix a JavaScript
  injection via AST type confusion in `compile()`/`precompile()` (CVE-2026-106446 /
  GHSA-8r5x-fm3f-whwj, critical, CVSS 9.8) and an unsafe inline embedding of
  precompiled templates (CVE-2026-106444, medium). `handlebars` is pulled in only as a
  dev-dependency of `gscan` (theme validation) and is pinned there, so the version is
  forced via a Yarn `resolutions` override until `gscan` ships a patched release.

## 3.1.0

### Added

- **`unmountIslands()`**, and the island runtime now collects a disposer returned by `mount`
  as well as by `enhance`, so an island owning timers or in-flight requests can be stopped.
  Ghost navigation is still a full page load, so nothing calls it yet.

## 3.0.0

A rewrite of the theme's front-end pipeline and templates. Ghost still renders every page
on the server; the theme now ships its own build, its own fonts and its own icons, and
makes **no third-party requests at all**.

### Changed — build and delivery

- **Gulp is gone; Vite builds the assets** ([#210](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/210)).
  Tailwind CSS v4 runs through the Vite plugin, and the build emits exactly what the
  templates link: hashed JS/CSS plus a set of manifest partials. `gulpfile.js` and the
  committed `assets/built/*.js|css` sources are gone.
- **Interactive UI moved to islands** ([#212](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/212)).
  A template declares a mount point (`<div data-island="…">`) and the runtime loads that
  island's chunk, and its framework, only where the markup asks for it. Nothing breaks
  with JavaScript disabled.
- **No third-party requests** ([#221](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/221)).
  Inter and Roboto Mono are self-hosted (latin + latin-ext woff2, `font-display: swap`),
  and the icons are inline SVG. The theme previously loaded three stylesheets from
  `fonts.googleapis.com` and cdnjs.

### Changed — templates

- **Locale templates are thin wrappers over shared layouts**
  ([#220](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/220)).
  `default*.hbs`, `home*.hbs`, `post.hbs` and `custom-es.hbs` now delegate to
  `partials/shell.hbs`, `partials/collection-layout.hbs` and `partials/post-layout.hbs`.
  Edit those, not the wrappers.
- **Colours are semantic tokens** ([#222](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/222)).
  `text-white` / `text-gray-400` / `bg-gray-800` / `border-gray-700` and the old `dark-*`
  names were replaced by `text-strong`, `text-muted`, `bg-subtle`, `border-border-strong`
  and friends, so a palette is a list of values rather than a rewrite of every template.
- **Light and dark palettes with a toggle.** **Dark is the default**, for everyone and
  regardless of the operating system; light is what a reader gets when they choose it. The
  choice persists and is applied before the first paint, so it never flashes.
- **A page can finally declare its own language.** `page.hbs` extended the English shell, so
  `/que-es-sredevops/` — a page titled *"Quiénes somos"* — declared `lang="en"`. There is no
  automatic route to the page's tags from a layout, so this mirrors what posts already do:
  `custom-page-es.hbs` extends `default-es.hbs`, with the shared body in
  `partials/page-body.hbs`. **Select Template → `page-es` on each Spanish page**; until then
  that page keeps declaring `lang="en"`.
- **Post cards declare their own language.** `/` has no filter and serves a mixed feed under
  `<html lang="en">`, so Spanish cards were announced with an English voice. Each card now
  emits `lang` read from the post's own URL prefix — the locale collection's permalink.
- **Island UI follows the page, not the site** ([#227](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/227)).
  The table of contents, share buttons, mobile menu, theme toggle and the code-block copy
  button spoke the site language, so a Spanish post showed `<html lang="es">` above English
  chrome — while `locales/es.json` already held every one of those strings. The content locale
  is now threaded from the shell, which is the only level that knows it.
- **The error page no longer emits an empty class token**, so `<body class=" …">` is gone.
- **`error.hbs` added**, self-contained (no layout, no partials, no helpers) so an error
  page cannot depend on the pipeline that may be what broke.

### Removed

- `assets/vendor/prism.js` — code highlighting comes from Prism via npm, in an island
  that only loads on pages that contain code
  ([#218](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/218)).
- The tocbot CDN dependency and its stylesheet; the table of contents is an island
  ([#214](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/214)).
- The inline `onclick`/`alert()` sharing links; share buttons are an island
  ([#215](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/215)).
- `custom-notocbot.hbs`, unused by any post. A post still assigned to it falls back to
  `post.hbs`.

### Documentation and tests

- `docs/adr/0001` (Vite and islands), `docs/adr/0002` (theming) and
  `docs/v3-roadmap.md` record the decisions, including the ones that did not work.
- `yarn verify` is the gate: GScan compatibility, the shipped-file manifest, unit tests
  for island behaviour, a bundle smoke test, and a check that every CSS class in a
  template or island resolves in the built stylesheet.
- Golden HTML fixtures captured from a real Ghost instance
  ([#217](https://github.com/sredevopsorg/sredevopsorg-ghost-theme/pull/217)) detect
  unintended markup changes between phases. `fixtures.mjs diff` now refuses to compare when
  `raw/` is newer than `current/`: it previously reported "All fixtures match" against two
  stale captures, a green that no template change could break.

### Upgrading

- **Ghost 6** is required, as before; **Node 24** is required to build the theme.
- Posts in a locale collection must be assigned that locale's template (`custom-es`) for
  `<html lang>` to be that language. A Ghost layout cannot see the post's tags, so the
  theme cannot infer it — see `docs/v3-roadmap.md`, Phase 4 notes.
- Pages are the same: assign `page-es` to a Spanish page, or it keeps declaring `lang="en"`.
- The theme's *interface* strings (search, sign-in, pagination, the subscribe form) still
  follow the site language, because Ghost's translate helper has no per-page form. This is a
  decision waiting to be made rather than an oversight — see the Phase 6 notes.
- If you forked a template, expect the class renames above; the mapping is in the
  Phase 5b commit.

## Earlier versions

2.x was the gulp-built, dark-only line. No changelog was kept.
