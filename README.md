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

    vercel deploy --prod --yes --scope ozmos

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).
