# Installation & Setup

This page guides you through creating a GitBook space and preparing your GitHub repository for sync.

## Step 1: Create a GitBook Account

1. Go to [https://gitbook.com](https://gitbook.com)
2. Click **Sign up** and choose to sign up with GitHub (recommended) or email
3. Select the **Free** plan for personal use

## Step 2: Create a New Space

A **Space** in GitBook is equivalent to a documentation site or book.

1. After logging in, click **+ New Space** in the left sidebar
2. Give your space a name (e.g., `My Documentation`)
3. Choose **Blank space** to start fresh
4. Click **Create**

## Step 3: Prepare Your GitHub Repository

Your GitHub repository needs to follow a specific structure for GitBook to read it correctly.

### Required Files

| File | Purpose |
|---|---|
| `README.md` | The landing/home page of your documentation |
| `SUMMARY.md` | Defines the navigation structure (left sidebar) |
| `.gitbook.yaml` | Optional config file for advanced settings |

### Recommended Folder Structure

```
my-repo/
├── README.md          ← Home page
├── SUMMARY.md         ← Navigation table of contents
├── .gitbook.yaml      ← GitBook config (optional)
├── section-one/
│   ├── README.md      ← Section landing page
│   └── page.md        ← Individual content page
└── section-two/
    ├── README.md
    └── another-page.md
```

## Step 4: Initialize the Repository

```bash
# Create a new directory
mkdir my-gitbook-docs
cd my-gitbook-docs

# Initialize git
git init

# Create required files
echo "# Welcome" > README.md
touch SUMMARY.md

# Make your first commit
git add .
git commit -m "Initial documentation setup"
```

---

Next: [Quick Start Guide →](quick-start.md)
