# AnjaliCare landing site

A plain static site (no build step, no framework) for the AnjaliCare iPhone app.
Deploys automatically to GitHub Pages on every push to `main`.

## Live URL (once set up)

https://lagunava.github.io/anjalicare/

## One-time setup

1. Create a **public** repository named `anjalicare` on GitHub.
2. Push these files to its `main` branch:
   ```sh
   git init
   git add .
   git commit -m "AnjaliCare landing site"
   git branch -M main
   git remote add origin git@github.com:lagunava/anjalicare.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages → Build and deployment → Source**
   and select **GitHub Actions**.
4. The `Deploy to GitHub Pages` workflow runs on that first push.
   Every later push to `main` redeploys automatically — no further steps.

## Notes

- All links in the page are relative, so the site works under the
  `/anjalicare/` subpath. If the repo is renamed, only the URL above changes.

- **WebGL Duo section (2026-12-05):** the “See it open” section is a live 3D iPhone Duo that opens
  from the Care Recipients list to the Care Card spread, autoplaying in a
  loop (drag to rotate; any interaction stops the loop). It lives in
  `duo/` as prebuilt output adapted from
  [akashtdev/iphone-duo-animation](https://github.com/akashtdev/iphone-duo-animation)
  (MIT, three.js) — no build step needed to deploy. The static open-Duo
  image behind it is the poster/fallback while the 3.5 MB model loads (lazy-loaded below the fold). The hero itself stays a static picture.
  To update the screens later, replace `duo/assets/anjalicare/inner.jpg`
  (open spread, ~1600×1125) and `duo/assets/anjalicare/outer.jpg`
  (closed outer display, ~774×1125) — no rebuild required.

- The App Store button currently reads "Coming soon to the App Store" and is
  not linked — swap it for a real App Store badge link in `index.html`
  (the `store-pill` spans) once the app is live.
- The hero shows the closed-Duo Care Recipients screenshot
  (`assets/hero-closed-duo.png`, pre-framed — no CSS border) and the brand
  mark/favicon use the app icon (`assets/icon.png`). The Screens section
  reuses the two pre-framed Duo images (`assets/open-duo.png`,
  `assets/hero-closed-duo.png`) as placeholders under the Timeline /
  Medications / Assistant captions until the real pages arrive — swap the
  `src`s then. The old raw hero `assets/care-card.png` is unused and can
  be deleted.
- Content refreshed 2026-11-28 to match the app (Procedure Cards,
  vaccinations, dose check-off, voice Assistant), and again 2026-12-05
  (Eye Prescription card, taken/skipped/missed doses, clinic doses
  sharing one visit, Care Card contents; pricing split into Free /
  Pro monthly-yearly / Pro Lifetime boxes — prices unchanged).
- `.nojekyll` tells Pages to serve the files as-is instead of running Jekyll.
