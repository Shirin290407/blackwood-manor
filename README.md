# Blackwood Manor — AI Murder Mystery Game

> An interactive 1920s murder mystery powered by Claude AI. Interrogate suspects, collect clues, and accuse the killer.

## Live App URL
**https://blackwood-manor.vercel.app** ← replace with your URL after deploying

---

## What it does
A fully interactive detective game where Claude plays all 5 suspects in real-time. You interrogate them, discover clues embedded in their responses, and when ready — make your accusation. Every conversation is dynamic and unique. The killer is fixed (Miss Millicent), but how you get there changes every game.

**Tech stack:** Single HTML file · Vanilla JS · Claude Sonnet via Anthropic API · Deployed on Vercel

---

## Deploy to Vercel (step by step)

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "feat: blackwood manor murder mystery"
git remote add origin https://github.com/YOUR_USERNAME/blackwood-manor.git
git push -u origin main
```

### 2. Deploy on Vercel
- Go to https://vercel.com/new
- Import your GitHub repo
- Framework preset: **Other**
- Click **Deploy** → get live URL in ~20 seconds

### 3. Environment variable
In Vercel → Project → Settings → Environment Variables:
- Key: `ANTHROPIC_API_KEY`
- Value: your key from https://console.anthropic.com

> Note: This app calls the Anthropic API from the browser (fine for a student project). For production, move the API call to `/api/chat.js` as a Vercel serverless function.

### 4. Rolling redeploy
```bash
# Make a change, then:
git add . && git commit -m "update" && git push
# Vercel auto-redeploys on every push to main
```

---

## Project structure
```
blackwood-manor/
├── index.html    ← entire app (HTML + CSS + JS)
├── vercel.json   ← deployment config
├── .gitignore
└── README.md
```

## Assignment checklist
- [x] Interactive AI-powered game (murder mystery)
- [x] Deployed on Vercel (free PaaS)
- [x] vercel.json deployment config
- [x] Environment variable (ANTHROPIC_API_KEY) documented
- [x] Rolling update / redeploy instructions
- [x] README with public URL and deployment steps
- [x] Source code in submission folder

---
*Assignment 8 — Deploy a Vibe Coded App to Modern PaaS*
