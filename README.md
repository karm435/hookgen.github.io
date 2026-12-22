# ViralHook website

The website for Viral Hook Generator, at https://viralhookgenerator.karmaacademy.com.au. It's plain HTML and CSS with no build step.

- `index.html` is the home page. Every other page is `<name>/index.html`.
- `assets/css/site.css` holds the styles for every page. The colours and fonts match the app's Scrapbook design.
- `assets/js/analytics.js` loads Google Analytics and the Meta Pixel.
- The header and footer are repeated in every page, so change them in all six files.

Both apps link to `/termsofuse/` and `/privacypolicy/`, so don't move or rename those folders.

Pushing to `main` deploys the site to GitHub Pages through `.github/workflows/static.yml`.
