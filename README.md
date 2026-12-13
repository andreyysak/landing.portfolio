# Portfolio

A personal portfolio landing page, built with plain HTML and SCSS and no frameworks. The goal is a fast, minimal one-page site with a dark grid background, expressive typography and subtle animations.

> **Status:** live at <https://andreyysak.github.io/landing.portfolio/>.

## What works now

- Header with section navigation and a language switch, hero, about, services, commercial and personal projects, experience, skills, education, contacts and footer
- Ukrainian (`index.html`) and English (`en/index.html`) versions
- CSS-only animations and hover effects (grid beams, entrance, scroll reveals, progress bar), disabled for `prefers-reduced-motion`
- Responsive layout, skip link, semantic landmarks
- Custom fonts (Manrope and JetBrains Mono), loaded locally
- SCSS architecture split into `core` and `section` styles

Both language pages are plain HTML, so a content change has to be made in both.

## Branches

- `develop` — development
- `dev` — GitHub Pages publishes from it: `git checkout dev && git merge --ff-only develop && git push`

## Tech stack

- HTML5
- SCSS (compiled to `styles/index.css`)
- Local web fonts

## Getting started

```bash
git clone https://github.com/andreyysak/landing.portfolio.git
cd landing.portfolio
```

Open `index.html` in a browser. The compiled stylesheet is committed, so no build step is needed to view the page.

To change the styles, edit the SCSS files and recompile with the [Sass](https://sass-lang.com/install) CLI:

```bash
sass --watch styles/index.scss styles/index.css
```

## Project structure

```text
.
├── index.html            # Ukrainian
├── en/index.html         # English
├── fonts/                # Manrope, JetBrains Mono
├── image/                # favicon
└── styles/
    ├── index.scss        # entry point
    ├── index.css         # compiled output
    ├── core/             # reset, fonts, variables, typography, grid, layout, animation
    └── section/          # one file per section
```

## Author

Andrii Sak — frontend developer (React, Next.js, Vue).
[LinkedIn](https://www.linkedin.com/in/andrii-sak-4a3839329/) · [GitHub](https://github.com/andreyysak)
