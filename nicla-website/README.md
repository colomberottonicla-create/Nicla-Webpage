# Nicla Personal Website (Static)

This is a minimal static website for Nicla Colomberotto. It uses Tailwind CSS via CDN and is ready to be uploaded to GitHub and published via GitHub Pages.

## What's included
- `index.html` — main website file
- `assets/profile.jpg` — profile photo (replace if you want)
- `assets/Nicla_CV.pdf` — placeholder CV file (replace with your real CV)
- `README.md` — this file

## Quick local preview (no build steps)
1. In Finder, double-click `index.html` to open it in your default browser.
2. Or in Terminal:
   ```bash
   open index.html
   ```

## Step-by-step: Upload to GitHub & enable GitHub Pages (Mac)

### Option A — GitHub website (recommended)
1. Go to https://github.com and sign in.
2. Click **New** to create a new repository.
   - Repository name: `nicla-website` (or your choice)
   - Public repository
   - Do NOT initialize with README (we will push local files)
3. On your Mac, open Terminal and run:
   ```bash
   cd /path/to/nicla-website
   git init
   git add .
   git commit -m "Initial commit — Nicla website"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/nicla-website.git
   git push -u origin main
   ```
4. In GitHub, go to **Settings → Pages**, and set:
   - Source: **Branch** `main` and **/ (root)**
   - Save. Wait a minute — your site will be live at `https://YOUR_USERNAME.github.io/nicla-website/`.

### Option B — Using GitHub CLI (if installed)
1. Install `gh` if you haven't: `brew install gh`
2. Authenticate: `gh auth login`
3. Create repo and push:
   ```bash
   cd /path/to/nicla-website
   gh repo create nicla-website --public --source=. --remote=origin --push
   gh pages create --branch main --path .
   ```

## Replace the photo or CV
- Swap `assets/profile.jpg` with your own image (same filename) or edit `index.html`.
- Replace `assets/Nicla_CV.pdf` with your full CV PDF.

## Notes
- This is a static site (no build). Tailwind is used via CDN for simplicity.
- If you prefer a React + Vite project with build steps, tell me and I’ll scaffold it.

