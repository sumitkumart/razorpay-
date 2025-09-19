# Readme

Short project overview

This repository is a static marketing site built with plain HTML and Tailwind CSS, scaffolded to run with Vite for local development. The UI and assets are taken from the original `index.html`.

Project structure (relevant files)
- `index.html` — main page that references `main.css`, external fonts and Feather icons.
- `main.css` — compiled stylesheet referenced by `index.html` (produced from Tailwind/PostCSS in this project).
- `src/input.css` — Tailwind input file (source for generating `main.css`).
- `images/` — all image assets used by the site (logo, hero image, icons, etc.).
- `p/` — additional images used in the design.
- `package.json` — contains the `start` script which runs Vite.

Quick start

Prerequisites:
- Node.js (16+ recommended)

Install dependencies:

```bash
npm install
```

Start a local development server (Vite):

```bash
npm start
```

Open `http://localhost:5173` (or the port reported by Vite) to view the site.

Notes and tips
- `index.html` loads `main.css` directly. During development Vite serves files from the project root so changes to `index.html`, `src/input.css`, or assets will be reflected live.
- Tailwind is installed as a dev dependency. If you want a production build, add a `build` script to `package.json`: `"build": "vite build"` and run `npm run build`.
- If `main.css` is missing, generate it from `src/input.css` using your PostCSS/Tailwind setup. The repository already includes `postcss.conifg.js` and `tailwind.config.js`.

Where to look in the code
- `index.html` — page markup, includes custom inline styles and links to external fonts and icons.
- `src/input.css` — Tailwind directives and custom styles to compile into `main.css`.
- `images/` and `p/` — all visual assets referenced by the page.

Want me to:
- Add a `build` script and example `postcss` command to compile `main.css`.
- Add deployment instructions (Netlify/Vercel/GitHub Pages).
- Add code comments or break the HTML into templated components.

"# razorpay-project" 
