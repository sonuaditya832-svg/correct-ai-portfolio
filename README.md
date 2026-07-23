# Correct AI — Model Reel Portfolio

A single-page cinematic portfolio for AI-generated video ad work, built as static HTML/CSS/JS. No build step, no dependencies — just `index.html` and a `videos/` folder.

## Deploy to GitHub Pages

1. **Create a new repo** on GitHub (e.g. `correct-ai-portfolio`). Public, no README/license needed — this folder already has one.
2. **Push this folder to it:**
   ```bash
   cd path/to/this/folder
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/correct-ai-portfolio.git
   git push -u origin main
   ```
3. **Turn on Pages:** on GitHub, go to your repo → **Settings → Pages** → under "Build and deployment", set **Source** to `Deploy from a branch` → pick **`main`** branch, **`/ (root)`** folder → **Save**.
4. GitHub will build the site and give you a live URL, usually:
   ```
   https://<your-username>.github.io/correct-ai-portfolio/
   ```
   First deploy can take a minute or two.

## No git experience?

You can also do this entirely in the browser:
1. Create the repo on GitHub (same as step 1).
2. Click **Add file → Upload files**, drag in `index.html` and the whole `videos` folder, commit.
3. Then do step 3 above (Settings → Pages) to turn it on.

## Notes

- Videos are compressed to 720×1280 (from the original 1080×1920 exports) specifically to keep this repo small and fast to load over Pages — git and Pages aren't built for large binaries, so this keeps things well under GitHub's limits.
- If you add more clips later, keep them in `videos/` and add a matching poster thumbnail to `videos/posters/` (used as the placeholder frame before playback).
- Everything is self-contained — no external services, APIs, or build tools required.
