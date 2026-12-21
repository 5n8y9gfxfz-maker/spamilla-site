# How the website works (and how to change it)

## Where it lives
- Repo: `spamilla-site` (public). Files are plain HTML + one CSS file. **No JavaScript,
  no tracking, no cookies, no third-party requests** — on purpose (privacy + no cookie banner).
- Hosting: **GitHub Pages**, deployed automatically by GitHub Actions on every push to `main`.

## See it now
- Live: https://5n8y9gfxfz-maker.github.io/spamilla-site/
- Locally: open `index.html` in a browser, or run `python3 -m http.server` in the repo folder
  and visit http://localhost:8000 .

## Files
```
index.html            the page (holding version for now)
assets/style.css      all styling (India palette, light/dark)
.github/workflows/pages.yml   builds + deploys on push
docs/dns-setup.md     how to connect spamilla.com
CNAME                 (added later, after DNS) — tells Pages the custom domain
```

## How a change goes live
1. Edit `index.html` or `assets/style.css`.
2. `git add -A && git commit -m "..." && git push`.
3. GitHub Actions runs: it checks there are **no external URLs**, then deploys.
4. ~1 minute later the live site updates.

## Rules the deploy enforces
- No `http(s)://` links to anything except `spamilla.com` (keeps the no-tracking promise).
  If you add an external link or font, the deploy **fails** on purpose.

## What's pending
- Real legal pages (`/privacy/`, `/terms/`, `/support/`, `/data-deletion/`) come in Phase 7a.
- The icon/favicon: the supplied artwork failed the small-size/mask checks; the site uses a
  **text wordmark** until a fitted icon is approved (see `spamilla/docs/brand.md`).
