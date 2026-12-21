# spamilla-site

Static website for **Spamilla**, served at https://spamilla.com via GitHub Pages (GitHub Actions deploy).

- Owner: `5n8y9gfxfz-maker`
- Pages URL (pre-domain): https://5n8y9gfxfz-maker.github.io/spamilla-site/
- No framework, no JavaScript, no analytics, no third-party requests.

## Local preview
Open `index.html` in a browser, or `python3 -m http.server`.

## Deploy
Push to `main` → `.github/workflows/pages.yml` deploys.

## Custom domain
`CNAME` is added **only after** DNS is confirmed (see `docs/dns-setup.md`).
