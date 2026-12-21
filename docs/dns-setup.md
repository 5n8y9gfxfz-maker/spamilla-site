# DNS setup for spamilla.com

Do this at your domain registrar (where spamilla.com DNS is managed).
Owner / GitHub account: **5n8y9gfxfz-maker** → Pages host `5n8y9gfxfz-maker.github.io`.

> **First:** delete any existing parking **A / AAAA / CNAME** records on the apex (`@`) and on `www`.
> **VERIFY** the four A IPs and four AAAA IPs below against GitHub's current page
> "Managing a custom domain for your GitHub Pages site" the day you add them (they change rarely).

## Step 1 — Verify the domain in GitHub (prevents takeover)
GitHub → your profile **Settings → Pages → "Verify a domain"** → enter `spamilla.com`.
GitHub shows a TXT record. Add it, then click Verify:

| Type | Host | Value |
|---|---|---|
| TXT | `_github-pages-challenge-5n8y9gfxfz-maker` | *(value GitHub shows)* |

## Step 2 — Point the domain at Pages

| Type | Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `5n8y9gfxfz-maker.github.io.` |

## Step 3 — Google Search Console (for OAuth brand verification later)
Search Console will give one more TXT on `@`. Add it when you reach that step:

| Type | Host | Value |
|---|---|---|
| TXT | `@` | *(value Google Search Console shows)* |

## Step 4 — tell me "DNS added"
Then I add the `CNAME` file (`spamilla.com`) to this repo, set the custom domain in
Pages, and enable **Enforce HTTPS** once the certificate is issued.

## Checks (run after records propagate, ~minutes to a few hours)
```
dig +short spamilla.com A
dig +short spamilla.com AAAA
dig +short www.spamilla.com CNAME
dig +short TXT _github-pages-challenge-5n8y9gfxfz-maker.spamilla.com
```
Expect the four A IPs, four AAAA IPs, and `5n8y9gfxfz-maker.github.io.` for www.

## Email (support@spamilla.com)
See repo `spamilla` → `docs/setup-guide.md` for free forwarding setup; the MX records
go here once you pick a provider.
