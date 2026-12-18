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

Styles are in `assets/css/style.css` and images in `assets/img/`. Logo files: `logo-mark.svg` (detailed mark, used in the header), `logo-small.svg` (simplified mark, used for the favicons), and `logo-full.svg` / `logo-full.png` (mark with wordmark; use the PNG in slides, since the SVG's text needs the Space Grotesk font). The header and footer are repeated on every page, so a change to either one must be made on all of them.

## Common edits

- **Add a lab member:** copy an `<article class="member">` block in `teams/index.html`, change the text, and add a square photo (about 600×600) to `assets/img/`.
- **Add a paper:** copy an `<li>` in `publications/index.html` into the right list, newest first. Bold Han's name with `<b>Zhu H</b>`.
- **Add a page:** also add its address to `sitemap.xml`, which lists the pages for search engines.

## Hosting and domain

- Repository: `ZhuLab-CUAnschutz/ZhuLab-CUAnschutz.github.io` (public). GitHub Pages publishes the `main` branch, root folder.
- Custom domain: `www.zhulabcuanschutz.com`, set by the `CNAME` file. Keep that file; deleting it takes the site off the domain.
- The domain is registered with Squarespace Domains. Its DNS records (Squarespace → Domains → DNS Settings → Custom records):
  - `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `CNAME` for `www` → `zhulab-cuanschutz.github.io`
  - `TXT` for `_github-pages-challenge-ZhuLab-CUAnschutz`: verifies the domain for the lab org on GitHub. Keep it.
- `robots.txt` allows search engines and points to `sitemap.xml`.
