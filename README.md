# Zhu Lab @ CU Anschutz — website

Source for https://www.zhulabcuanschutz.com, served by GitHub Pages.

Plain HTML and CSS, with no build step: edit a file, commit, and GitHub Pages republishes in about a minute.

| Page | File | URL |
|---|---|---|
| Home | `index.html` | `/` |
| Teams | `teams/index.html` | `/teams/` |
| Research | `news/index.html` | `/news/` (same address as the old Squarespace page) |
| Publications | `publications/index.html` | `/publications/` |
| Contact | `contact/index.html` | `/contact/` |

Styles are in `assets/css/style.css` and images in `assets/img/`. The header and footer are repeated on every page, so a change to either one must be made on all of them.

## Common edits

- **Add a lab member:** copy an `<article class="member">` block in `teams/index.html`, change the text, and add a square photo (about 600×600) to `assets/img/`.
- **Add a paper:** copy an `<li>` in `publications/index.html` into the right list, newest first. Bold Han's name with `<b>Zhu H</b>`.
- **Add a page:** also add its address to `sitemap.xml`, which lists the pages for search engines.

## Switching the domain from Squarespace

1. On GitHub, open **Settings → Pages**, set **Source** to *Deploy from a branch*, and choose `main` and `/ (root)`.
2. Check the site at the temporary `*.github.io` address.
3. Where the domain is registered, set these DNS records, and remove the old Squarespace A and CNAME records:
   - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www` → `<github-username>.github.io`
4. In **Settings → Pages**, set the custom domain to `www.zhulabcuanschutz.com`. Once the certificate is issued, tick **Enforce HTTPS**.
5. Remove the `<meta name="robots" content="noindex">` line from every page and delete `robots.txt`, so search engines can index the site again.
6. Cancel the Squarespace **website** plan, but keep the **domain** registration.
