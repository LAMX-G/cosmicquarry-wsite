# Cosmic Quarry: website

The public website for **Cosmic Quarry: Idle Asteroid Miner**, an idle asteroid-mining game for Android, published by Lamxit.

- `index.html`: the landing page (hero, features, screenshots, sectors, FAQ)
- `privacy/index.html`: the privacy policy that Google Play links to. The source text lives in the game repo at `store/privacy-policy.md`.
- `404.html`: the "page not found" page
- `style.css`: the shared styles. No external fonts, scripts, cookies or trackers.
- Hosted on GitHub Pages (branch `main`, folder `/`): https://lamx-g.github.io/cosmicquarry-wsite/

**At launch:** replace the two "Coming soon on Google Play" buttons in `index.html` (marked with a comment) with a link to https://play.google.com/store/apps/details?id=com.lamxit.cosmicquarry

**After changing `style.css`:** raise the `?v=` number in the stylesheet links (all three HTML files), so browsers don't keep showing an old cached stylesheet.
