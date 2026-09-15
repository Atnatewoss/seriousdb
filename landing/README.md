# seriousdb landing page

A self-contained static landing page for [seriousdb](https://github.com/danieldeer/seriousdb).

No build step, no dependencies, no frameworks — just a single HTML file with inline CSS.

## Deploy to Vercel

From the repo root:

```bash
npx vercel deploy landing/ --prod
```

Or via the Vercel dashboard:

1. Import the GitHub repo
2. Set **Root Directory** to `landing`
3. Framework Preset: **Other**
4. Deploy

## Preview locally

```bash
open landing/index.html
# or
python -m http.server 3000 -d landing
```

## What's included

```
landing/
├── index.html                      ← the full landing page (self-contained)
├── assets/seriousdb-docs.png       ← screenshot of the Swagger UI
├── vercel.json                     ← Vercel static config
└── README.md                       ← this file
```

## Customisation

All styles live inside the `<style>` block in `index.html`. There are no
external CSS or font files to edit. Colours are set as CSS custom properties
at the top of the stylesheet.
