# Peter Murimi Mwangi — Portfolio Website

A clean, modern, scroll-animated portfolio site ready for Vercel deployment.

---

## 🖼️ Adding Your Photos

Place your images inside the `images/` folder:

| File | Used For |
|------|----------|
| `images/profile.jpg` | Hero section — your main portrait (recommended: 400×500px or 4:5 ratio) |
| `images/about.jpg` | About section — a working/candid photo (recommended: 600×600px square) |
| `images/project1.jpg` | Project 1 thumbnail (recommended: 800×450px, 16:9) |
| `images/project2.jpg` | Project 2 thumbnail (recommended: 800×450px, 16:9) |
| `images/project3.jpg` | Project 3 thumbnail (recommended: 800×450px, 16:9) |

> The site shows friendly placeholders if images are missing — so it works before you add any photos.

---

## 🚀 Deploy to Vercel (3 steps)

### Option A — Drag and Drop (Easiest)
1. Go to [vercel.com](https://vercel.com) and sign up / log in
2. Click **"Add New Project"** → **"Deploy from template"** or just drag your folder
3. Drag the entire `portfolio/` folder onto the Vercel dashboard
4. Click **Deploy** — your site is live in ~30 seconds

### Option B — Via GitHub (Recommended for updates)
1. Create a free GitHub account at [github.com](https://github.com)
2. Create a new repository called `portfolio`
3. Upload all files (including the `images/` folder) to the repo
4. Go to [vercel.com](https://vercel.com) → **Add New Project** → Connect GitHub
5. Select your `portfolio` repo → click **Deploy**
6. Every time you push new photos or edits to GitHub, Vercel auto-redeploys ✨

### Option C — Vercel CLI
```bash
npm install -g vercel
cd portfolio
vercel
```
Follow the prompts — done.

---

## ✏️ Customising Content

All content is in `index.html`. Search for these markers to update:

- **Stats** (`7+`, `PhD`, `3`) — in the hero section
- **Project links** — change `href="#"` to your GitHub/live URLs
- **Timeline bullets** — update with your actual dates and achievements
- **Certifications** — add/remove cert cards as needed

---

## 📁 File Structure

```
portfolio/
├── index.html          ← Main site (all HTML, CSS, JS)
├── vercel.json         ← Vercel deployment config
├── README.md           ← This file
└── images/             ← Add your photos here
    ├── profile.jpg
    ├── about.jpg
    ├── project1.jpg
    ├── project2.jpg
    └── project3.jpg
```

---

## 📧 Contact Form

The contact form uses `mailto:` — clicking Send opens the visitor's email client pre-filled. No backend required.

To upgrade to a real form submission service (optional), replace the `handleSubmit` function in `index.html` with [Formspree](https://formspree.io) (free tier available).
