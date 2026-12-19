# Tenfaux website

Plain static site for tenfaux.com. No build step, no framework, no external scripts.

## Files

- `index.html` the whole home page
- `404.html` Cloudflare Pages shows this automatically for bad links
- `_headers` security headers (Cloudflare Pages and Netlify both read it)
- `robots.txt` and `sitemap.xml` for search engines
- `.gitignore` keeps junk out of git

Do NOT add `package.json`, `wrangler.toml` or any build config. They can trigger a build step and break the deploy.

## Cloudflare Pages (main host)

- Framework preset: **None**
- Build command: **leave empty**
- Build output directory: **`/`** (the repo root, where `index.html` lives)
- Production branch: **main**
- Root directory: leave empty

## Netlify (fallback, free tier)

- Build command: **leave empty**
- Publish directory: **`.`** (the repo root)
- Branch to deploy: **main**

## Optional: deploy from your computer with Wrangler (not needed)

Only if you ever want a manual deploy. Needs Node installed. Free.

    npx wrangler login
    npx wrangler pages deploy . --project-name tenfaux

Check Cloudflare's current docs before using it, since commands can change.

## Before going live

- Replace both `#REPLACE-BOOKING-LINK` links in `index.html`.
- Put your real minute cap in the pilot block.
- Replace the demo video placeholder. Video files must be in this folder (the CSP allows only your own files).

## Do not

- Do not host this on GitHub Pages (its rules forbid running a business from it).
- Do not touch trytenfaux.com or its DNS.
