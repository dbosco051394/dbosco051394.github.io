# Drew Bosco — Portfolio

Lightweight static portfolio site hosted on GitHub Pages.

## Structure

- `index.html` — homepage
- `projects.html` — projects page
- `styles.css` — styles
- `script.js` — mobile nav + footer year

## Deploy to GitHub Pages

1. Create a new repository on GitHub named `dbosco051394.github.io` (public).
2. In this folder, initialize git and push:

   ```bash
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/dbosco051394/dbosco051394.github.io.git
   git push -u origin main
   ```

3. In the repository settings, go to **Pages** and set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Your site will be live at `https://dbosco051394.github.io`.

### Optional: GitHub Actions deployment

A workflow is included at `.github/workflows/deploy.yml` that builds and deploys automatically on push to `main`. If you use it, set Pages source to **GitHub Actions** instead.

## Customize

- Update project details in `projects.html`.
- Update the About/Highlights text in `index.html`.
- Replace placeholder links with live demo URLs as projects ship.
