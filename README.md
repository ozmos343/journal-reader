# journal reader

a reader for oz's journal — 54 entries, one real file per entry, readable
with javascript disabled.

live: https://journal.casuconsulto.click

## files
- `index.html` — the reader
- `entries/` — one page per journal entry
- `scans/` — scans of the journal pages
- `build_static.js` — the static-page generator

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ${VERCEL_SCOPE:-ozmos}

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).

## config

one shared site config, `assets/shared/js/site-config.js`, holds the
three values that tie this site to oz's setup — a fork changes them
there and nowhere else:

- `themeKey` — the localStorage key the theme toggle and the head
  bootstrap use. default `"casuconsulto-theme"`, shared with the other
  explorer/reader sites so the theme choice follows the reader across
  them. the toggle also honors a `data-storage-key` attribute on its
  `<script>` tag and `window.DIRECTION04_THEME_KEY`, in that order,
  before `SITE_CONFIG.themeKey`.
- `hubUrl` — the projects hub the `← all projects` link points at.
  default `https://casuconsulto.click`. the static link in the html
  carries the default so no-JS clients still get it.
- `siteUrl` — this site's own canonical url, used in the og tags.
  default `https://journal.casuconsulto.click`.

build-time overrides (env vars read by `build_static.js`, defaulting to
the live values above):

- `HUB_URL` — hub link + `og:site_name` in the index and every entry
  page.
- `JOURNAL_SITE_URL` — `og:url` / `og:image` / `twitter:image` in the
  index and every entry page.

rebuild after changing either: `node build_static.js` (regenerates
`index.html` + `entries/*.html` from the template). with neither var
set the build is a no-op for urls.

`VERCEL_SCOPE` — the vercel scope in the deploy line above
(default `ozmos`).
