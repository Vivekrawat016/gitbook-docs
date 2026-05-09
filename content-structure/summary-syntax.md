# Writing the SUMMARY.md

The `SUMMARY.md` file is the **most important file** in your GitBook repository. It defines the entire left-hand navigation structure of your documentation site.

## What is SUMMARY.md?

GitBook reads the `SUMMARY.md` file to build the navigation sidebar. Without it, GitBook will not know how to order or link your pages.

Think of `SUMMARY.md` as the **table of contents** for your entire documentation site.

## Basic Syntax

```markdown
# Table of Contents

* [Page Title](path/to/page.md)
* [Another Page](path/to/another.md)
```

Each line is a bullet point (`*` or `-`) with a Markdown link:
- The **link text** becomes the navigation label
- The **path** is the relative path to the `.md` file from the repo root

## Section Headings

Use `##` headings to create group labels in the sidebar (these are not clickable links):

```markdown
# Table of Contents

## Getting Started

* [Introduction](README.md)
* [Installation](getting-started/installation.md)

## Core Concepts

* [Architecture](core-concepts/architecture.md)
* [Data Models](core-concepts/data-models.md)
```

## Nested Pages (Sub-Navigation)

Indent bullet points with **2 spaces** to create nested navigation:

```markdown
## Getting Started

* [Overview](getting-started/README.md)
  * [Installation](getting-started/installation.md)
  * [Quick Start](getting-started/quick-start.md)
    * [Step One](getting-started/step-one.md)
    * [Step Two](getting-started/step-two.md)
```

This produces a collapsible tree in the left sidebar.

## Dividers

Use `---` to add horizontal dividers between sections:

```markdown
* [Page One](page-one.md)

---

* [Page Two](page-two.md)
```

## Complete SUMMARY.md Example

```markdown
# Table of Contents

## Introduction

* [Welcome](README.md)

## Getting Started

* [Overview](getting-started/README.md)
  * [Installation & Setup](getting-started/installation.md)
  * [Quick Start Guide](getting-started/quick-start.md)

## Content Structure

* [Overview](content-structure/README.md)
  * [File & Folder Organization](content-structure/file-organization.md)
  * [Writing the SUMMARY.md](content-structure/summary-syntax.md)

## Navigation

* [Overview](navigation/README.md)
  * [Left Sidebar Navigation](navigation/left-sidebar.md)
  * [Right-Side Sub-Navigation](navigation/right-sidebar.md)

## Advanced

* [Overview](advanced/README.md)
  * [Publishing Your Documentation](advanced/publishing.md)
  * [Custom Domains](advanced/custom-domains.md)
```

## Common Mistakes to Avoid

| ❌ Mistake | ✅ Correct Approach |
|---|---|
| Linking to a file not in `SUMMARY.md` | Every page you want visible **must** be listed |
| Using absolute paths | Always use **relative** paths from repo root |
| Wrong indentation (tabs vs spaces) | Use exactly **2 spaces** for nesting |
| Missing `README.md` | Always have a `README.md` at the root and in each section |

## Tips for Large Documentation

- **Group related pages** into sections using `##` headings
- **Limit nesting to 2–3 levels** to avoid overwhelming readers
- **Keep navigation labels short** — they appear in a narrow sidebar
- **Order logically** — beginner content before advanced content

---

Next: [Navigation Overview →](../navigation/README.md)
