# Sashaank Suresh – Portfolio

Personal portfolio site. Plain HTML/CSS/JS, no build step.

## Files
- `index.html` – the whole site (styles and script are inline)
- `resume.pdf` – opened by the **View resume** button. Replace it with your latest Overleaf export (keep the name `resume.pdf`).
- `404.html` – friendly page for broken links
- `.nojekyll` – tells GitHub Pages to serve files as-is

## Publish on GitHub Pages
1. Create a new **public** repository on GitHub.
   - Name it `<your-username>.github.io` to get the URL `https://<your-username>.github.io`
   - Any other name (e.g. `portfolio`) gives `https://<your-username>.github.io/portfolio`
2. Upload `index.html`, `resume.pdf`, `404.html`, `.nojekyll`, and this README to the repository root
   (**Add file → Upload files**, then **Commit changes**).
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*,
   pick branch `main` and folder `/ (root)`, then **Save**.
4. Wait 1–2 minutes and open the URL shown on that page.

## Updating
Edit `index.html` (or replace `resume.pdf`), commit, and GitHub Pages redeploys automatically.

## Tip
Windows hides files that start with a dot. If `.nojekyll` doesn't show up in the upload dialog, create it on GitHub instead: **Add file → Create new file**, name it `.nojekyll`, leave it empty, and commit.
