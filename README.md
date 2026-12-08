# apitory-site

Static site for https://apitory.com — served by Cloudflare Pages from this repository (framework: None, build command: none, output: /). Push to `main` auto-deploys in about a minute.

Pages: `index.html` (GitHub Apps hero, DepDigest feature, data shelf), `actors.html` (catalogue of 40 live Actors), `actors/*.html` (one detail page per Actor), `articles.html` + `articles/*.html` (43 guides), `about.html`, `categories/*.html` (one page per Actor family), `style.css`, `sitemap.xml`, `robots.txt`.

Regenerate from `~/workspace/venture/apitory-site-tools/build_site.py` + `actors.json` — do not hand-edit the HTML.
