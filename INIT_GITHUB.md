# INIT_GITHUB.md — Shagun Aapka GitHub Setup
> Run these commands in PowerShell (or Git Bash, or your terminal) to push the project to GitHub.
> Execute one section at a time; read the "why" before each step.

---

## Prerequisites (you already have these)

- GitHub account: `the-surajbelwal` ✅
- Project folder: `C:\Users\thesu\Shagun-Aapka` ✅
- Files in folder: `CLAUDE.md`, `PROJECT_BRIEF.md`, `docs/PRODUCT_BLUEPRINT.md` ✅

---

## Step 1: Install Git (if not already installed)

| Option | Command | What it does |
|---|---|---|
| **Windows** | `winget install --id.Git.Git` | Installs Git for Windows (~50 MB) |
| **Alternative** | Download from <https://git-scm.com/> | Manual installer |
| **Check if already there** | `git --version` | Shows version if already installed |

**Do this once.** After installing, restart PowerShell (or open a new terminal).

---

## Step 2: Create the GitHub repo (one-time, in browser)

1. Open: <https://github.com/new>
2. Sign in with `the-surajbelwal`
3. Repository name: `shagun-aapka`
   - Description (optional): "Premium digital wedding gifting platform — Shagun Aapka"
   - Visibility: **Public** (recommended for open dev; private if you prefer)
   - **Do NOT** check "Add a README", ".gitignore", or "License"
4. Click **Create repository**
5. Copy the **HTTPS URL** from the "quick setup" section:
   - It will look like: `https://github.com/the-surajbelwal/shagun-aapka.git`
   - Or SSH: `git@github.com:the-surajbelwal/shagun-aapka.git`

**Reply with the URL** if you want me to verify, or just proceed.

---

## Step 3: Initialize Git & Push (run in PowerShell)

**Run these commands one at a time, in this folder:** `C:\Users\thesu\Shagun-Aapka`

```powershell
# 1. Initialize git
git init

# 2. Add all our files
git add -A

# 3. Commit with a clear message
git commit -m "chore: initial scaffold — CLAUDE.md + PROJECT_BRIEF.md + docs/blueprint"

# 4. Add the GitHub remote (replace URL if you used SSH)
git remote add origin https://github.com/the-surajbelwal/shagun-aapka.git

# 5. Rename branch to main (default on new repos)
git branch -M main

# 6. Push to GitHub (first push may ask for your GitHub password / PAT)
git push -u origin main
```

**What each does:**
- `git init` — turns this folder into a Git repo
- `git add -A` — stages all 3 files (CLAUDE.md, PROJECT_BRIEF.md, docs/)
- `git commit` — records them with a helpful message
- `git remote add origin` — connects to your GitHub repo
- `git branch -M main` — renames the default branch
- `git push -u origin main` — uploads everything; `-u` sets up tracking so future pushes are just `git push`

---

## Step 4: Verify on GitHub

1. Refresh <https://github.com/the-surajbelwal/shagun-aapka>
2. You should see: `CLAUDE.md`, `PROJECT_BRIEF.md`, `docs/`
3. Click each to confirm the content looks right.

---

## Step 5: (Optional) Enable GitHub Codespaces or VS Code integration

- In GitHub repo → Code → Codespaces → Create codespace (gives you a full dev environment in the browser).
- Or: clone the repo into VS Code locally: `git clone https://github.com/the-surajbelwal/shagun-aapka.git`

---

## Next: Stage 2 — Scaffold Next.js

Once Step 3 is done and the repo has our 3 files, we'll run:

```powershell
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir --import-map
```

This creates a full Next.js 14 project right here, with TypeScript, Tailwind CSS, App Router.

Then:
```powershell
npm run dev
```
opens `http://localhost:3000` — you should see the default Next.js welcome page.

---

# Summary checklist

- [ ] Git installed (`git --version` works)
- [ ] GitHub repo created (`shagun-aapka`, empty or with readme disabled)
- [ ] Files pushed (`git push -u origin main` succeeded)
- [ ] Verified on GitHub.com

Once Steps 1–3 are done, reply "github ready" and I'll guide you through the Next.js scaffold.
