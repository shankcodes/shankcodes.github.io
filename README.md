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

## AI answers and visitor feedback (Cloudflare Worker + Gemini)
The code is in `worker/worker.js`. It holds no secrets; keys live in Cloudflare.

1. **Gemini key:** go to https://aistudio.google.com, choose **Get API key → Create API key**, and copy it.
2. **Create the Worker:** sign up free at https://dash.cloudflare.com → **Workers & Pages → Create → Create Worker**.
   Name it `portfolio-api`, click **Deploy**, then **Edit code**. Replace everything with the contents of
   `worker/worker.js` and click **Deploy**.
3. **Feedback storage:** **Storage & Databases → Workers KV → Create namespace**, name it `portfolio-feedback`.
   Then open your Worker → **Settings → Bindings → Add → KV namespace**, variable name **`FEEDBACK`**,
   and pick `portfolio-feedback`.
4. **Secrets:** Worker → **Settings → Variables and Secrets → Add**, type **Secret**:
   - `GEMINI_API_KEY` = your Gemini key
   - `ADMIN_TOKEN` = a long random password (use your password manager's generator). You'll type it in admin.html.
   Optional plain-text variable: `GEMINI_MODEL` (default `gemini-3.1-flash-lite`).
5. **Check it:** open `https://portfolio-api.<your-subdomain>.workers.dev/health`. It should show `{"ok":true,...}`.
6. **Connect the site:** in `index.html`, set `var API_BASE = "https://portfolio-api.<your-subdomain>.workers.dev";`
   then commit and push. In `admin.html`, the **Visitor feedback** card asks for the same URL and your admin token.

Never paste the Gemini key or admin token into the website files or into chat.
