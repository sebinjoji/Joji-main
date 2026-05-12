# JOJI Marketing

Premium marketing services website — built on trust, driven by excellence.

## Project Structure

```
joji-marketing/
├── index.html          # Main HTML page
├── style.css           # All styles
├── main.js             # JavaScript (loader, nav, form, scroll animations)
├── vercel.json         # Vercel deployment config
├── .gitignore
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions → auto-deploy to Vercel
```

## Deploy to Vercel (2 ways)

### Option A — Vercel Dashboard (easiest, no CLI needed)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Leave all settings as default (it's a static site)
5. Click **Deploy** — done ✓

Your site will be live at `https://joji-marketing.vercel.app` (or a custom domain).

### Option B — GitHub Actions CI/CD (auto-deploy on every push)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → link your project
3. In your Vercel project settings → **Tokens** → create a token
4. In GitHub repo → **Settings → Secrets and variables → Actions**, add:
   - `VERCEL_TOKEN` — your Vercel token
5. Every push to `main` will now auto-deploy via `.github/workflows/deploy.yml`

## Local Development

Just open `index.html` in your browser — no build step needed.

Or use a simple local server:

```bash
# Python
python3 -m http.server 3000

# Node (npx)
npx serve .
```

Then visit `http://localhost:3000`

## Customization

| What to change | Where |
|---|---|
| Brand name / copy | `index.html` |
| Colors, fonts, spacing | `style.css` (CSS variables at top) |
| Loader, nav, form logic | `main.js` |
| Vercel settings / headers | `vercel.json` |

### Change the gold accent color

In `style.css`, update the `:root` variables:

```css
:root {
  --gold: #C9A84C;       /* main gold */
  --gold-light: #E8C97A; /* hover gold */
}
```

## License

© 2025 JOJI Marketing. All rights reserved.
