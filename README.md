# Anurag Agrahari — Developer Portfolio

Interactive Neovim-inspired ML & AI Engineer portfolio featuring an animated code-wall intro (`/`), terminal-style file wheel & command bar (`/site/`), 8 color themes, GitHub activity & stack visualizations, and project walkthroughs.

- **Intro & Code Wall:** `/` (`index.html`, `glimpse.js`)
- **Interactive Editor:** `/site/` (`site/index.html`, `site/editor.js`, `site/terminal.js`)
- **Resume:** `/resume.pdf`
- **Previous 3D Next.js Portfolio:** Archived on branch [`legacy-3d-portfolio`](../../tree/legacy-3d-portfolio)

## Local Preview

```sh
python serve.py 8767
```

Open `http://localhost:8767/` and `http://localhost:8767/site/`.

## Updating Data

Edit `portfolio.config.json` and regenerate static JSON/HTML/SVG files:

```sh
node scripts/build-data.mjs --fetch-public-github
```

## Deploy (Vercel / Render)

Zero-build static site (`vercel.json` sets `framework: null`, `outputDirectory: "."`). Deploy directly from the `main` branch.

## Credits & License

Built on [`pavanjoshi914/dev-portfolio-template`](https://github.com/pavanjoshi914/dev-portfolio-template) under the [MIT License](./LICENSE).
