# Domain and DNS

## Current state

- Address: **https://synapseatgt.org** (connected 1 December 2026).
- `www.synapseatgt.org` and `synapseatgt.github.io/website/` both forward to it.
- Registrar: **Porkbun**. DNS is managed in Porkbun (Account → Domain Management → DNS).
- Domain verified in the GitHub organization (Settings → Pages), which stops anyone else claiming it on GitHub.

### DNS records at Porkbun

| Type | Host | Answer | Why |
| --- | --- | --- | --- |
| A | *(blank)* | 185.199.108.153 | GitHub Pages |
| A | *(blank)* | 185.199.109.153 | GitHub Pages |
| A | *(blank)* | 185.199.110.153 | GitHub Pages |
| A | *(blank)* | 185.199.111.153 | GitHub Pages |
| AAAA | *(blank)* | 2606:50c0:8000::153 | GitHub Pages (IPv6) |
| AAAA | *(blank)* | 2606:50c0:8001::153 | GitHub Pages (IPv6) |
| AAAA | *(blank)* | 2606:50c0:8002::153 | GitHub Pages (IPv6) |
| AAAA | *(blank)* | 2606:50c0:8003::153 | GitHub Pages (IPv6) |
| CNAME | www | synapseatgt.github.io | `www` address |
| TXT | _github-pages-challenge-synapseatgt | *(code from GitHub)* | GitHub domain verification; keep it |

Don't delete any of these. Porkbun's default "parking" records (pointing to `pixie.porkbun.com`) must stay deleted.
GitHub's current IP list: <https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site>

## Connecting a custom domain

1. DNS:
   - **Subdomain** (e.g. `synapse.gtorg.gatech.edu`, `www.synapseatgt.org`): a `CNAME` record pointing to `synapseatgt.github.io`.
   - **Apex** (`synapseatgt.org`): `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (check GitHub's docs for the current list), plus `www` as a CNAME.
2. Repository **Settings → Pages → Custom domain**: enter the domain, save, wait for the DNS check.
3. Tick **Enforce HTTPS** once the certificate is issued (can take up to an hour).
4. **Actions → Build and deploy → Run workflow.** The workflow reads the new URL and switches the base path from `/website` to `/` automatically; no code change is needed.
5. Verify the site on three devices, then update the URL in `README.md` and below.

(Because the workflow deploys with GitHub Actions, a `public/CNAME` file is not needed; the Settings page is the source of truth.)

## Record (keep up to date)

| Item | Value |
| --- | --- |
| Domain | synapseatgt.org |
| Registrar / owner | Porkbun, account: [club account email] |
| Bought | 1 December 2026 |
| Renewal date | [check in Porkbun] |
| Auto-renew | [confirm ON in Porkbun] |
| DNS records | See table above |
| Where the registrar login is stored | Password manager vault (see ACCOUNTS.md) |
