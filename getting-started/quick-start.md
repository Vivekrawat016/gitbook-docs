# Quick Start Guide

Get your GitBook documentation live in under 10 minutes by following these steps.

## Overview

```
GitHub Repo  ──Git Sync──▶  GitBook Space  ──Publish──▶  Public URL
```

## Step 1: Push Your Repository to GitHub

After setting up your local repository (see [Installation](installation.md)), push it to GitHub:

```bash
# Create a new repo on GitHub first (via github.com), then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

> **Tip:** Create the GitHub repository as **empty** (no README, no .gitignore) so there are no merge conflicts when you push.

## Step 2: Connect GitBook to GitHub

1. Open your GitBook space
2. Click **Settings** (gear icon) in the left sidebar
3. Navigate to **GitHub Sync**
4. Click **Connect with GitHub**
5. Authorize GitBook to access your GitHub account
6. Select your repository from the dropdown
7. Choose branch: `main`
8. Set root path: `/` (the root of your repo)
9. Click **Sync**

## Step 3: Verify the Sync

After connecting, GitBook will import all your Markdown files. You should see:

- Your `README.md` rendered as the home page
- Your `SUMMARY.md` rendered as the left sidebar navigation
- All nested pages appearing under their respective sections

## Step 4: Edit and Commit

You can now edit documentation in two ways:

### Option A: Edit in GitBook
Use GitBook's visual editor. Changes are automatically committed to your GitHub repository.

### Option B: Edit in Your Code Editor
Edit `.md` files locally, push to GitHub, and GitBook automatically syncs the changes.

```bash
# Edit a file, then:
git add .
git commit -m "Update documentation"
git push
```

## Step 5: Publish

Once your content looks good, publish your space:

1. Click **Share** in the top-right corner
2. Toggle **Publish to web** to ON
3. Copy your free `*.gitbook.io` URL
4. Share it with anyone!

---

Next: [Content Structure →](../content-structure/README.md)
