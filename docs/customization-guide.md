# Customization guide

Everything lives in three files: `index.html`, `style.css`, `script.js`.

## Change your name & copy

Open `index.html` and edit these sections:
- **Nav logo** (`.nav__logo`)
- **Hero** (`.hero__title`, `.hero__lede`)
- **About** section
- **Projects** cards
- **Skills** tags
- **Contact** email + social links
- `<title>` and `<meta name="description">` in `<head>`

## Colors

Colors are CSS custom properties defined at the top of `style.css`:

```css
:root {
  --bg:        #0b1020;   /* Page background */
  --surface:   #131a30;   /* Card background */
  --text:      #e6ebff;   /* Body text */
  --muted:     #94a3b8;   /* Secondary text */
  --primary:   #7c5cff;   /* Brand color */
  --primary-2: #22d3ee;   /* Accent color */
  --accent:    #f472b6;   /* Highlight */
}
```

Change these six values and the whole site rebrands instantly.

## Fonts

The site uses [Inter](https://fonts.google.com/specimen/Inter) (body) and [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) (display), loaded from Google Fonts in `index.html`.

To swap: change the `<link href=...>` line in `<head>` and update `--font-sans` / `--font-display` in `style.css`.

## Projects

Duplicate a `<article class="card">` block inside `<div class="projects">` and update:
- `background-image` → the project screenshot in `assets/images/`
- `<h3>` → project name
- `<p>` → short description
- `href` on `.card__link` → case study URL

## Resume

Replace `assets/resume/Elliot-Resume.pdf` with your own PDF (keep the filename or update the `href` in the nav CTA).

## Animations

Reveal-on-scroll is opt-in — add class `reveal` to any element. It fades and slides up when it enters the viewport (see `script.js`).

## Favicon

Replace `favicon.ico` and/or `assets/icons/favicon.svg` with your own mark.
