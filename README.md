# Sashaank Suresh – Portfolio

Personal portfolio site. Plain HTML/CSS/JS, no build step. Live at https://shankcodes.github.io

## Files
- `index.html` – the site (styles and script inline)
- `admin.html` – private analytics dashboard (shows nothing until you enter your GoatCounter API key)
- `resume.pdf` – opened by the **View résumé** button. Replace it with your latest export (keep the name).
- `img/` – portrait and award photos
- `vendor/sqljs/` – SQLite engine for the "Query my résumé" section (sql.js, MIT licence)
- `404.html`, `robots.txt`, `sitemap.xml`, `.nojekyll` – housekeeping for GitHub Pages

## Turn on visit counting (GoatCounter, free, no cookies)
1. Sign up at https://www.goatcounter.com/signup and choose the code **shankcodes**
   (the site already points to `shankcodes.goatcounter.com`).
2. In GoatCounter go to **Settings** and tick **"Allow adding visitor counts on your website"**, then save.
   This powers the public *Site analytics* section.
3. For the admin page: your username (top right) → **API** → **New API key**, tick only
   **Read statistics**, and save. Open `https://shankcodes.github.io/admin.html` and paste the key.

## Publish or update
Upload every file and folder to the root of the `shankcodes.github.io` repository
(**Add file → Upload files**, drag the whole unzipped folder contents in, then **Commit changes**).
GitHub Pages redeploys automatically in 1–2 minutes.
