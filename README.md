# Portfolio demo

Landing page for Justine Montgomery, a Design Systems Designer. Built from the `Web/landing` frame in the Figma file "Step-by-step portfolio".

## Structure

- `index.html` – page markup (nav, intro, case studies, about, footer)
- `styles.css` – styles; design tokens at the top of the file mirror the Figma variables
- `assets/portrait.png` – portrait image (exported from the Figma layer "Funky 2")
- `vercel.json` – Vercel config (clean URLs)

## Run locally

It is a static site. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

Import the repo on Vercel with the default settings. No build step is needed.
