# Bidhya Portfolio — Operational Quickstart Guide

All environments, packages, interpreters, and tasks are managed through Pixi. Clean command references are documented below.

---

## 🚀 Quickstart Commands

### 1. Synchronize & Deploy to Staging (Cloudflare Preview)
This imports draft notebooks, compiles them locally, pushes the source code to `dev`, and deploys the static files to `gh-pages-dev` (which Cloudflare monitors for instant preview).

#### Option A: One-step Automated Command (Recommended)
```bash
pixi run stage-deploy "your git commit message"
```
This runs a safe automated build script (`stage_deploy.sh`) which:
1. **Syncs & Sanitizes**: Runs `sync_docs.py` to copy files from base folder and convert/move for deployment.
2. **Git Commit & Push (`dev` branch)**: Commits any changes to `dev` (message defaults to a timestamp if none is given), then always pushes `dev`, so commits you made by hand beforehand go up too.
3. **Builds & Pushes HTML**: Compiles the final site elements internally and pushes them safely to the isolated `gh-pages-dev` branch for Cloudflare to serve.


#### Option B: Step-by-Step Manual Commands
If you prefer running commands individually instead of the automated script:
```bash
# 1. Sync & sanitize notes
pixi run sync-docs

# 2. Commit and push source files to dev branch
git add .
git commit -m "sync: update draft notes"
git push origin dev

# 3. Compile static HTML files locally and push to Cloudflare staging branch
pixi run mkdocs gh-deploy --remote-branch gh-pages-dev --force
```

---

### 2. Live Local Preview
Launches a hot-reloaded development preview server locally.
```bash
pixi run serve
```
*   **Preview Link**: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

---

### 3. Deploy to Production (GitHub Pages Live Site)

> ⚠️ Run `pixi run sync-docs` first if you edited any KBase source. The production workflow
> builds from committed `docs/` and does **not** sync, so an unsynced edit publishes stale content.

Once the Cloudflare preview looks good, merge dev into main:

```bash
git checkout main
git merge dev
git push origin main
git checkout dev
```

> **Do not squash-merge `dev` into `main`.** It breaks the shared history between the branches, so later
> merges conflict.

---

## 🛠️ Diagnostics & Utilities (Optional)

### Sync Files Only (Without Compiling or Deploying)
```bash
pixi run sync-docs
```

### Build Only (Without Deploying)
```bash
pixi run build
```
