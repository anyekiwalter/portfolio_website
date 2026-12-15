# Anyeki Walter, Portfolio

Personal portfolio of Anyeki Walter, Electrical Engineering student at Makerere University.
A static site (HTML, CSS and a little JavaScript) with no build step.

## Structure

- `index.html` – page content and sections
- `styles.css` – layout and theme (light and dark mode follow the visitor's system setting)
- `script.js` – mobile menu, active section highlight, scroll reveal
- `assets/` – images

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml`, which publishes the site with GitHub Pages
(Settings > Pages > Source: GitHub Actions).
