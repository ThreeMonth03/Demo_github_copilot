# Hugo Test Site for GitHub Pages

This repository contains a brand-new Hugo-powered static site configured for the custom subdomain `https://hugo.threemonth03.com/`.

## Local development

1. Install Hugo (extended version recommended).
2. From the repository root, run:

```bash
hugo server -D
```

3. Open the local preview URL shown by Hugo, usually `http://localhost:1313/`.

## GitHub Pages deployment

This repository uses GitHub Actions to build the Hugo site and deploy it to GitHub Pages.

Important: before the custom domain works, update your DNS so that `hugo.threemonth03.com` points to GitHub Pages. After that, GitHub Pages can serve the site at `https://hugo.threemonth03.com/`.

## Safety note

This repository is intentionally separate from the existing personal website. The deployment target for this repository is the new `hugo.threemonth03.com` subdomain only, not `www.threemonth03.com` or `threemonth03.com`.
