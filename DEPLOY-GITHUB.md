# Deploy to GitHub Pages (step-by-step)

This folder is a complete static website. Upload **this entire folder** as the repository root.

## Option A — GitHub website (no Git install)

1. Create a free account at [github.com](https://github.com) if needed.
2. Click **+** → **New repository**.
3. Repository name example: `renewed-peptides`
4. Public → **Create repository**.
5. On the empty repo page, click **uploading an existing file**.
6. Drag **all files and the `products` folder** from:

   `Desktop\Grok Build\renewed-peptides`

   Include:
   - `index.html`
   - `Logo.png`
   - `Logo.svg`
   - `README.md`
   - `.nojekyll` (important)
   - `products\` (all 8 images)

7. Click **Commit changes**.
8. Go to **Settings** → **Pages**.
9. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** (or **master**), folder **/** (root)
10. Save. Wait 1–2 minutes.
11. Open the site URL shown on the Pages settings (e.g. `https://USERNAME.github.io/renewed-peptides/`).

## Option B — GitHub Desktop (easier app)

1. Install [GitHub Desktop](https://desktop.github.com/).
2. File → **Add Local Repository** → choose this folder  
   (or **Create a New Repository** pointing at this folder).
3. Publish repository to GitHub.
4. On github.com: **Settings** → **Pages** → deploy from `main` / root.

## Option C — Git command line

Install [Git for Windows](https://git-scm.com/download/win), then:

```powershell
cd "$env:USERPROFILE\Desktop\Grok Build\renewed-peptides"
git init
git add .
git commit -m "Initial commit: Renewed Peptides website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Then enable Pages as in Option A step 8–11.

## Checklist before uploading

- [ ] `index.html` is in the **root** of the repo (not inside another folder)
- [ ] `products/` folder uploaded with all images
- [ ] `Logo.png` uploaded
- [ ] `.nojekyll` uploaded (helps GitHub Pages serve files correctly)
- [ ] Pages enabled on branch `main`, folder `/ (root)`

## After it is live

Test:

- Homepage loads
- Product images show
- Logo shows
- WhatsApp **Order** buttons open chat to @RenewedPeps

## Custom domain (optional)

In repo **Settings → Pages → Custom domain**, add your domain and follow GitHub’s DNS instructions.
