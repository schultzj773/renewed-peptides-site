# Renewed Peptides

Premium research peptide storefront. Static site — ready for **GitHub Pages**.

Orders go through WhatsApp **@RenewedPeps** (no cart/checkout).

## Folder structure (everything you need)

```
renewed-peptides/
├── index.html          # Full website
├── Logo.png            # Brand logo + favicon
├── Logo.svg            # Fallback logo
├── products/           # Catalog images
│   ├── retatrutide.jpg
│   ├── klow.jpg
│   ├── tesamorelin.jpg
│   ├── semax.jpg
│   ├── mots-c.jpg
│   ├── nad-plus.jpg
│   ├── selank.jpg
│   └── epithalon.jpg
├── .nojekyll           # Required for clean GitHub Pages serving
├── .gitignore
└── README.md
```

All asset paths are **relative** — works on GitHub Pages with no build step.

## Deploy with GitHub Pages

### 1. Create a GitHub repository

1. Go to [github.com/new](https://github.com/new)
2. Name it (example: `renewed-peptides` or `renewedpeps.github.io`)
3. Leave it empty (no README if this folder already has one)
4. Create repository

### 2. Push this folder

Open PowerShell in this folder:

```powershell
cd "$env:USERPROFILE\Desktop\Grok Build\renewed-peptides"

git init
git add .
git commit -m "Initial commit: Renewed Peptides website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPO` with your GitHub values.

### 3. Turn on GitHub Pages

1. Repo → **Settings** → **Pages**
2. **Source**: Deploy from a branch
3. **Branch**: `main` / folder `/ (root)`
4. Save

Your site will be at:

```
https://YOUR_USERNAME.github.io/YOUR_REPO/
```

If the repo is named `YOUR_USERNAME.github.io`, it will be:

```
https://YOUR_USERNAME.github.io/
```

Allow 1–2 minutes after the first push for Pages to go live.

## Local preview

Double-click `index.html`, or:

```powershell
start "$env:USERPROFILE\Desktop\Grok Build\renewed-peptides\index.html"
```

## Customization

| Item | Where |
|------|--------|
| Products / prices | `PRODUCTS` array in `index.html` |
| WhatsApp handle | `WHATSAPP_HANDLE` near top of the script |
| WhatsApp phone (optional) | `WHATSAPP_PHONE` (country code + number, digits only) |
| Logo | Replace `Logo.png` |
| Product photos | Replace files in `products/` |

## Catalog (price sheet)

| Product | Size | Price |
|---------|------|-------|
| Retatrutide | 20mg | $80 |
| KLOW | 80mg | $80 |
| Tesamorelin | 10mg | $50 |
| Semax | 10mg | $40 |
| MOTS-C | 10mg | $40 |
| NAD+ | 500mg | $40 |
| Selank | 10mg | $40 |
| Epithalon | 10mg | $40 |

## Notes

- Tailwind CSS, Font Awesome, and Google Fonts load from CDNs (needs internet).
- No Node/npm build required.
- Research-use disclaimer is on the site — keep it if you publish publicly.
