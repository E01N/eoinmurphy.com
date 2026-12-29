# eoinmurphy.com

Web design site with three sample sites, hosted on GitHub Pages. Plain HTML, no build step.

- `index.html`: homepage. `img/`: screenshots of the samples used on it.
- `samples/guesthouse`, `samples/bakery`, `samples/dentist`: invented businesses.
- Fonts are under the SIL Open Font License (see `fonts/`). Photos are CC0 public domain.

## Restoring the old CV site

It's saved in the `cv-site` branch and the `cv-site-2026-12-29` tag:

    git rm -rq . && git checkout cv-site-2026-12-29 -- . && git commit -m "Restore CV site" && git push
