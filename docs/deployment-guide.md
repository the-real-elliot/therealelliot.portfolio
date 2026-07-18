# Deployment guide

This site is 100% static — no build step, no server code. Deploy it to any static host.

## GitHub Pages (recommended)

1. Create a new GitHub repository, e.g. `portfolio`.
2. From this project folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment**.
4. Source: **Deploy from a branch**. Branch: `main`, folder: `/ (root)`. Save.
5. Wait ~60 seconds. Your site is live at `https://<your-username>.github.io/<repo>/`.

### Custom domain
- Add a `CNAME` file at the root with your domain (e.g. `elliot.dev`).
- Configure DNS: `CNAME` record pointing to `<your-username>.github.io`.
- Enforce HTTPS in **Settings → Pages**.

## Netlify

- Drag & drop the `portfolio/` folder onto [app.netlify.com/drop](https://app.netlify.com/drop), OR
- Connect the GitHub repo and Netlify will auto-deploy. No build command needed. Publish directory: `/`.

## Vercel

- Import the GitHub repo in Vercel. Framework preset: **Other**. Build command: (leave blank). Output directory: `.`.

## Cloudflare Pages

- Connect the repo. Build command: (blank). Build output directory: `/`.

## Updating the site

Edit files locally, commit, and push. GitHub Pages redeploys automatically (usually within a minute).

## Before publishing checklist

- Update your name, bio, links, and projects in `index.html`.
- Replace placeholder project images in `assets/images/`.
- Replace `assets/resume/Elliot-Resume.pdf` with your real resume.
- Update `sitemap.xml` and `robots.txt` with your production URL.
- Update social links and email in the Contact section.
