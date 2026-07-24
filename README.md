# Aventis — Generative AI & Agentic AI for the Workplace

A single-page landing page for the 2-day SkillsFuture/WSQ course. Static HTML/CSS, no build step, no dependencies.

## Structure

```
.
├── index.html      # the entire page (markup + styles)
├── vercel.json     # static hosting config (clean URLs)
└── .gitignore
```

## Before you deploy

Open `index.html` and update these placeholders:

- `mailto:enquiry@aventis.edu.sg...` — real enquiry email
- `tel:+6560000000` — real phone number
- `#brochure` link in the "Download Brochure" buttons — point this at your actual PDF (e.g. `/brochure.pdf`, and add that file to this folder)
- Confirm the course fee, funding wording, and intake dates in the copy

## Deploy — push to GitHub

```bash
cd aventis-landing
git init
git add .
git commit -m "Initial commit: Aventis AI course landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Deploy — Vercel

**Option A — Dashboard**
1. Go to [vercel.com/new](https://vercel.com/new)
2. Import the GitHub repo you just pushed
3. Framework preset: choose **Other** (or leave as detected — it's a static site, no build command needed)
4. Click **Deploy**

**Option B — CLI**
```bash
npm i -g vercel
cd aventis-landing
vercel
```
Follow the prompts (link to a new project, accept the defaults). Vercel will detect the static `index.html` automatically — no build step required.

Once deployed, any future push to `main` will auto-redeploy via Vercel's GitHub integration.
