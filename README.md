# First Hugo Site (assignment)

This repository contains a starter Hugo site for the assignment. It includes sample content (homepage + two posts), a sample profile image, and a GitHub Actions workflow to build and deploy the site to GitHub Pages.

What I changed/added:

- `hugo.toml` — set theme to `PaperMod` and added author/site params
- `content/_index.md` — homepage/business-card content
- `content/posts/` — two example posts
- `static/images/profile.svg` — sample uploaded image referenced on the homepage
- `.github/workflows/gh-pages.yml` — workflow to build and deploy to `gh-pages`

Important next steps you must run locally (cannot be performed automatically here):

1. Add the PaperMod theme as a git submodule (run from the project root):

   git init
   git submodule add https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod

2. Start the local dev server (include drafts if needed):

   hugo server -D

3. Commit and push to GitHub (create a repository first):

   git add .
   git commit -m "Initial site for Hugo assignment"
   git branch -M main
   git remote add origin <your-github-repo-url>
   git push -u origin main

4. (Optional) Deploy keys / Actions setup

   - The workflow deploys to `gh-pages` using `secrets.ACTIONS_DEPLOY_KEY`. Follow the peaceiris/actions-gh-pages docs to create and add a deploy key or modify the workflow to use `GITHUB_TOKEN` instead.

Notes and tips

- Theme: I set `theme = 'PaperMod'` (you can change to another theme if you'd like). Please do not use `ananke` per assignment rules.
- Images: `static/images/profile.svg` is a simple SVG placeholder. Replace with your own uploaded image (put files into `static/images/`).
 - Images: `static/images/profile.svg` is a simple SVG placeholder. Replace with your own uploaded image (put files into `static/images/`).
 
How to add the photo you attached

1) From WSL (recommended if you use the WSL shell):

   cp /mnt/c/Users/bizim/Downloads/IMG_3900.jpeg /home/bizimana61/first-hugo-site/static/images/profile.jpg

   - Adjust the source path if your Windows username or file name differs.
   - Adjust the destination path if your project is located elsewhere under WSL.

2) From Windows PowerShell (if you prefer):

   Copy-Item 'C:\Users\bizim\Downloads\IMG_3900.jpeg' -Destination 'C:\wsl.localhost\Ubuntu-24.04\home\bizimana61\first-hugo-site\static\images\profile.jpg'

   - If the WSL path isn't available via the `\wsl.localhost\...` UNC path on your machine, copy the file into the repository working folder directly (wherever you keep the repo) and then commit.

Notes:

- The homepage (`content/_index.md`) now references `/images/profile.jpg`. After copying the file into `static/images/profile.jpg`, run `hugo server -D` and the photo should display.
- If you'd like, I can add an image-optimizing step or a small script to resize/convert the photo automatically before committing.
- If you prefer to vendor the theme instead of a git submodule, clone the theme into `themes/PaperMod`.

If you'd like, I can:

- Add a contact page with a Formspree form snippet.
- Tweak the PaperMod config to match the layout of Prof. Stephens-Martinez or Noam Chomsky example.
use this profile picture please: ![alt text](IMG_3900.jpeg)
