# Point spamilla.com at your site — plain step-by-step

**Owner / GitHub account:** `5n8y9gfxfz-maker` → GitHub Pages host `5n8y9gfxfz-maker.github.io`
**Site is already live here meanwhile:** https://5n8y9gfxfz-maker.github.io/spamilla-site/

## The idea in one line
Your website files sit on GitHub. You add a few **DNS records** at your registrar
(where you bought the domain) that say "spamilla.com → GitHub's servers". GitHub then
issues a **free HTTPS certificate** automatically.

You do this once. Changes take minutes to a few hours to spread ("propagate").

---

## Step 0 — before you touch anything
- Log in to your **registrar** (where spamilla.com is managed). Find the **DNS** / "DNS records"
  / "Manage DNS" screen for spamilla.com.
- **Delete any existing records** on the apex (`@`) and on `www` of type **A, AAAA, or CNAME**
  (registrars often add a "parking" page — it will fight these new records). Leave NS/SOA alone.

> "Host" `@` means the bare domain `spamilla.com`. Some registrars want you to leave the host
> **blank** instead of typing `@` — same thing. "www" means `www.spamilla.com`.

---

## Step 1 — prove you own the domain (do this first; prevents takeover)
1. On GitHub, go to **your avatar → Settings → Pages → "Add a domain"** (or **Verify a domain**).
2. Type `spamilla.com`. GitHub shows you **one TXT record** that looks like:
   - Host: `_github-pages-challenge-5n8y9gfxfz-maker`
   - Value: a long random string GitHub gives you.
3. Add that TXT record at your registrar, wait a minute, click **Verify** on GitHub.

---

## Step 2 — point the domain at GitHub Pages
Add these **9 records** at your registrar. (A = IPv4 address, AAAA = IPv6, CNAME = alias.)

| # | Type | Host | Value | Meaning |
|---|---|---|---|---|
| 1 | A | `@` | `185.199.108.153` | spamilla.com → GitHub |
| 2 | A | `@` | `185.199.109.153` | (same, backup server) |
| 3 | A | `@` | `185.199.110.153` | |
| 4 | A | `@` | `185.199.111.153` | |
| 5 | AAAA | `@` | `2606:50c0:8000::153` | IPv6 version |
| 6 | AAAA | `@` | `2606:50c0:8001::153` | |
| 7 | AAAA | `@` | `2606:50c0:8002::153` | |
| 8 | AAAA | `@` | `2606:50c0:8003::153` | |
| 9 | CNAME | `www` | `5n8y9gfxfz-maker.github.io.` | www → your site (note the trailing dot) |

Leave **TTL** at the default (e.g. 1 hour / 3600). If you use **Cloudflare**, set these to
**DNS only** (grey cloud, not orange) — do not proxy GitHub Pages.

> **VERIFY the day you add them:** open GitHub's page "Managing a custom domain for your
> GitHub Pages site" and confirm the four A IPs above still match (they change very rarely).

---

## Step 3 — email (support@spamilla.com)
Email uses **MX** records, which do **not** conflict with the A/AAAA records above.
Free setup via **iCloud+ Custom Email Domain** (you have iCloud+) is in the app repo:
`spamilla/docs/setup-guide.md` §5. Add Apple's MX + SPF + apple-domain + DKIM records on this
same DNS screen (MX does not conflict with the A/AAAA records).

---

## Step 4 — tell me "DNS added"
Then I: add the `CNAME` file (`spamilla.com`) to this repo, set the custom domain in
GitHub Pages, and turn on **Enforce HTTPS** once the certificate is issued (can take up to
an hour after the domain resolves). You don't need to do anything for the certificate.

---

## How to check it worked (run in Terminal)
```
dig +short spamilla.com A           # expect the four 185.199.10x.153 lines
dig +short spamilla.com AAAA        # expect the four 2606:50c0 lines
dig +short www.spamilla.com         # expect 5n8y9gfxfz-maker.github.io.
dig +short TXT _github-pages-challenge-5n8y9gfxfz-maker.spamilla.com
```
Nothing showing yet = still propagating; wait and re-run. When A records resolve,
`https://spamilla.com` will start working (certificate may lag by up to an hour).

## If something's wrong
- **Still shows a parking page:** you missed deleting an old A/CNAME on `@` or `www`.
- **"Domain's DNS record could not be retrieved" on GitHub:** records haven't propagated — wait.
- **"not secure" / no padlock:** certificate not issued yet; wait, then I tick Enforce HTTPS.
