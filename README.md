# SiberAI Security Checklists

Static HTML checklists for defensive cybersecurity education (English). Official site: [siberai.net](https://siberai.net/en).

This repository is a **source tree for import** into a static host such as Vercel, Netlify, or Cloudflare Pages. `index.html` is at the repository root. It is **not** a copy of the GitHub Pages education hub (`kralmarket/siberai-kaynaklar`). A live edition of these checklists already exists at `https://siberai-security-checklists.surge.sh/`; a new import should use its own origin.

## After you deploy

1. In `robots.txt` and `sitemap.xml`, replace the placeholder `https://SITE_ORIGIN` with the new public origin, **without** a trailing slash (example: `https://example.vercel.app`).
2. Do **not** canonicalize these pages to the GitHub Pages hub, the Surge edition, or another existing SiberAI mini-site.
3. Do **not** turn GitHub Pages on for this repository just to obtain another `github.io` URL. `kralmarket.github.io` is already in use.

No account, payment, or personal data is collected by these files. Content is educational and defensive only.
