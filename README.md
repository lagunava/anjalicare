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
- The App Store button currently reads "Coming soon to the App Store" and is
  not linked — swap it for a real App Store badge link in `index.html`
  (the `store-pill` spans) once the app is live.
- The hero shows a real Care Card screenshot (`assets/care-card.png`) and
  the brand mark/favicon use the app icon (`assets/icon.png`). The three
  phones in the Screens section are still CSS illustrations — swap each
  `.phone` block for an `<img>` when you have real screenshots of those
  screens.
- Content refreshed 2026-11-28 to match the app (Procedure Cards,
  vaccinations, dose check-off, voice Assistant).
- `.nojekyll` tells Pages to serve the files as-is instead of running Jekyll.
