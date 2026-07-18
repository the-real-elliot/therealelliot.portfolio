# Project structure

```
portfolio/
├── index.html              # Main page (all sections)
├── style.css               # All styles (design tokens + components)
├── script.js               # Nav toggle, reveal animations, footer year
├── 404.html                # Custom 404 for GitHub Pages
├── README.md               # Overview & quick start
├── LICENSE                 # MIT license
├── favicon.ico             # Browser tab icon
├── manifest.json           # PWA manifest
├── robots.txt              # Search engine directives
├── sitemap.xml             # Sitemap for crawlers
│
├── assets/
│   ├── css/                # (Reserved for extra stylesheets)
│   ├── js/                 # (Reserved for extra scripts)
│   ├── images/             # Project images & OG cover
│   │   ├── project-1.svg
│   │   ├── project-2.svg
│   │   ├── project-3.svg
│   │   └── og-cover.svg
│   ├── icons/              # Vector icons & favicons
│   │   └── favicon.svg
│   ├── fonts/              # (Self-hosted fonts, if you switch off Google Fonts)
│   ├── videos/             # (Optional video assets)
│   └── resume/             # Downloadable resume PDF
│       └── Elliot-Resume.pdf
│
├── screenshots/            # Preview images for README / marketing
│   ├── homepage.png
│   ├── mobile.png
│   └── desktop.png
│
└── docs/
    ├── deployment-guide.md
    ├── customization-guide.md
    └── project-structure.md
```

## Section anchors

- `#home`     → Hero
- `#about`    → About
- `#projects` → Selected work
- `#skills`   → Skills
- `#contact`  → Contact

## How the code fits together

- `index.html` uses semantic HTML5 (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`).
- `style.css` is organized in blocks: tokens → base → layout → components → utilities.
- `script.js` is a single small module: mobile nav, reveal-on-scroll, and dynamic year.
