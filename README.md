# Bryan Alang'o — Portfolio

Static portfolio site. Product & Learning Experience Designer for early-learner and low-literacy education products.

## What's inside

- `index.html` — homepage (start here)
- `case_study_toto.html` — Toto Code (live product + mobile redesign), flagship
- `case_study_phonics.html` — Sound It Out (early literacy concept)
- `mockups_count_with_me.html` — Count With Me (early numeracy concept)
- `case_study_mobile.html` — A coding app a seven-year-old can use
- `design_system.html` — the early-learner design system and engineering handoff
- `case_study_01.html` … `case_study_05.html` — curriculum & learning design
- `.nojekyll` — tells GitHub Pages to serve files as-is

Every page is fully self-contained. All images are embedded, so there are no separate asset files and nothing can break a link.

## Deploy to GitHub Pages

1. Create a new repository on GitHub, for example `portfolio`.
2. Upload every file in this folder to the repository root (keep `index.html` at the top level).
3. In the repo, go to **Settings > Pages**.
4. Under **Build and deployment > Source**, choose **Deploy from a branch**.
5. Set branch to `main`, folder to `/ (root)`, then **Save**.
6. Wait about a minute. Your site is live at `https://<your-username>.github.io/<repo-name>/`.

### Command line

    git init
    git add .
    git commit -m "Portfolio"
    git branch -M main
    git remote add origin https://github.com/<your-username>/<repo-name>.git
    git push -u origin main

Then enable Pages in Settings as above.

## Custom domain (optional)

In **Settings > Pages > Custom domain**, add your domain and create a `CNAME` record at your registrar pointing to `<your-username>.github.io`.
