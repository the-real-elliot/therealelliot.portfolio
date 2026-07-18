# TheRealElliot — Portfolio

A modern, responsive, single-page portfolio built with vanilla HTML, CSS, and JavaScript. Ready to deploy on GitHub Pages, Netlify, Vercel, or any static host.

## ✨ Features

- Fully responsive (mobile → desktop)
- Smooth reveal-on-scroll animations (IntersectionObserver)
- Animated hero with gradient orbs
- Accessible navigation with mobile drawer
- SEO ready: meta tags, Open Graph, JSON-LD, sitemap, robots.txt
- PWA-ready manifest
- Custom 404 page
- Zero build step — pure static files

## 🚀 Quick start

Just open `index.html` in a browser, or serve locally:

```bash
# Any static server works. Examples:
npx serve .
# or
python3 -m http.server 8080
```

## 📦 Deploy to GitHub Pages

1. Create a repository on GitHub (e.g. `portfolio`).
2. Push these files to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under **Source**, choose **Deploy from a branch**, pick `main` / `/ (root)`, and save.
5. Your site will be live at `https://<your-username>.github.io/portfolio/` within a minute or two.

See [`docs/deployment-guide.md`](docs/deployment-guide.md) for full details, including Netlify and Vercel.

## 🎨 Customize

See [`docs/customization-guide.md`](docs/customization-guide.md) — change colors, fonts, copy, and content in minutes.

## 🗂 Project structure

See [`docs/project-structure.md`](docs/project-structure.md) for a full breakdown.

## 📄 License

MIT — see [`LICENSE`](LICENSE).
