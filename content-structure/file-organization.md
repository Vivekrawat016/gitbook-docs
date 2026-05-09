# File & Folder Organization

How you organize files and folders in your GitHub repository directly determines how your GitBook documentation is structured. This page explains the recommended conventions.

## The Golden Rule

> Every folder is a **section**. Every `.md` file inside it is a **page**. A `README.md` inside a folder is the **section's landing page**.

## Recommended Repository Structure

```
my-docs/
├── .gitbook.yaml              ← GitBook configuration
├── README.md                  ← Home page
├── SUMMARY.md                 ← Navigation table of contents
│
├── getting-started/           ← Section: Getting Started
│   ├── README.md              ← Section landing page
│   ├── installation.md        ← Nested page
│   └── quick-start.md         ← Nested page
│
├── core-concepts/             ← Section: Core Concepts
│   ├── README.md
│   ├── architecture.md
│   └── data-models.md
│
└── reference/                 ← Section: Reference
    ├── README.md
    ├── api.md
    └── cli.md
```

## Naming Conventions

Good naming makes your repository easy to navigate and your URLs readable.

| ✅ Good | ❌ Avoid |
|---|---|
| `getting-started/` | `GettingStarted/` |
| `quick-start.md` | `QuickStart.md` |
| `api-reference.md` | `api reference.md` |
| `README.md` | `index.md` |

### Rules to Follow
1. **Use lowercase** for all file and folder names
2. **Use hyphens** (`-`) instead of spaces or underscores
3. **Use `README.md`** as the entry point for every folder
4. **Keep names short and descriptive** — they become URL slugs

## The `.gitbook.yaml` Configuration File

The `.gitbook.yaml` file at the root of your repository tells GitBook where to find your core files:

```yaml
root: ./

structure:
  readme: README.md
  summary: SUMMARY.md
```

### Configuration Options

| Option | Description | Default |
|---|---|---|
| `root` | Root directory of your docs | `./` |
| `structure.readme` | Path to the home page | `README.md` |
| `structure.summary` | Path to the navigation file | `SUMMARY.md` |

## Deeply Nested Content

You can nest content multiple levels deep:

```
docs/
├── SUMMARY.md
├── guide/
│   ├── README.md
│   ├── basics/
│   │   ├── README.md
│   │   ├── step-one.md
│   │   └── step-two.md
│   └── advanced/
│       ├── README.md
│       └── configuration.md
```

> **Warning:** While GitBook supports deep nesting, keep your hierarchy to **3 levels maximum** for readability. Deeper nesting makes navigation confusing for users.

## Assets and Images

Store images and other assets in a dedicated folder:

```
docs/
├── README.md
├── assets/
│   ├── images/
│   │   ├── diagram-1.png
│   │   └── screenshot.png
│   └── files/
│       └── sample.pdf
```

Reference images in your Markdown files using relative paths:

```markdown
![Architecture Diagram](../assets/images/diagram-1.png)
```

---

Next: [Writing the SUMMARY.md →](summary-syntax.md)
