# INOVARA Vending: product catalogue website

Static site (HTML, CSS and vanilla JavaScript, no build step) with the full INOVARA catalogue of 11 machines.

## Structure

```
index.html          the whole website
404.html            branded "page not found" page
robots.txt          allows search engines
.nojekyll           tells GitHub Pages to serve files as-is
assets/             product photos, icons and favicon
```

## Deploy on GitHub Pages

1. Create a new GitHub repository (for example `inovara-vending`).
2. Upload the **contents** of this folder to the repository root, so `index.html` and the `assets` folder sit at the top level.
3. Go to **Settings > Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repository-name>/`.

To use a custom domain, add it under Settings > Pages > Custom domain.

## Editing

- Machine data (names, features, specs, photos) is in the `P` array near the bottom of `index.html`.
- Colors and fonts are the variables at the top of the `<style>` block.
- Replace a photo by overwriting the file in `assets/` with the same name.
- Popcorn (10) and Frozen Yogurt (11) currently show general information only; replace their specs in the `P` array once confirmed.
