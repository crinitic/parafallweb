# parafallweb

The website for Parafall, at <https://parafall.rlo.one>: a home page and the
privacy policy that the Google Play listing links to
(<https://parafall.rlo.one/privacy.html>). Plain HTML and CSS, no build step.

## Hosting (GitHub Pages)

1. On GitHub, **Settings → Pages**: Source **Deploy from a branch**, branch
   `master`, folder `/ (root)`. The `CNAME` file sets the custom domain.
2. At the DNS provider for `rlo.one`, add a record:
   `parafall` **CNAME** `crinitic.github.io.`
3. Once GitHub has checked the domain, tick **Enforce HTTPS** on the Pages
   settings page.

## Editing

- The images in `images/` are made from `assets/branding/` in the game's
  repository (`splash.png` for the logo, `icon.png` for the icons).
- When the game starts using data in a new way (beyond the online leaderboard),
  update `privacy.html` and its "Last updated" date **before** that version
  is released.
- Preview locally with `python3 -m http.server` in this folder, then open
  <http://localhost:8000>.
