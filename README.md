# Payal — Portfolio Website

A single-page, dynamic portfolio site built with plain HTML/CSS/JS (no build step) — beige & brown "system status" themed design, with a CI/CD-pipeline-styled navigation bar.

## Structure
```
.
├── index.html        # entire site (markup + styles + scripts)
├── assets/
│   └── profile.jpg   # profile photo used in the About section
├── netlify.toml       # Netlify deploy config
└── README.md
```

## 1. Push to your GitHub repo

You already have the repo created. From this folder, run:

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/Payalsonal/<your-repo-name>.git
git push -u origin main
```

> Replace `<your-repo-name>` with the actual repository name you created on GitHub.

## 2. Deploy on Netlify

**Option A — Connect via Git (recommended, auto-deploys on every push):**
1. Go to https://app.netlify.com and log in (you can sign in with GitHub).
2. Click **Add new site → Import an existing project**.
3. Choose **GitHub**, authorize Netlify, and select your portfolio repository.
4. Build settings:
   - Build command: *(leave empty)*
   - Publish directory: `.`
5. Click **Deploy site**. Netlify will give you a live URL like `payal-portfolio.netlify.app`.
6. (Optional) Go to **Site settings → Domain management** to set a custom subdomain or connect your own domain.

**Option B — Drag and drop (fastest, no auto-deploys):**
1. Go to https://app.netlify.com/drop
2. Drag the whole project folder into the browser window.
3. Your site goes live instantly with a generated URL.

## 3. Update content later

Everything lives in `index.html` — experience, projects, tech stack, and contact details are plain HTML, so you can edit text directly. Replace `assets/profile.jpg` to change your photo (keep the same filename, or update the `src` in the About section).

## 4. Resume button

The "Let's talk" / resume link in the nav currently points to `#contact`. If you'd like a downloadable resume button instead, add your resume PDF to `assets/resume.pdf` and update the link in `index.html`:
```html
<a href="assets/resume.pdf" download class="resume-btn">Resume ↓</a>
```
