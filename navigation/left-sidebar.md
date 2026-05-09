# Left Sidebar Navigation

The left sidebar is the primary navigation system in GitBook. It shows your documentation's full structure and lets readers jump to any section or page quickly.

## How It Works

The left sidebar is **entirely controlled by your `SUMMARY.md` file**. GitBook reads `SUMMARY.md` and renders it as the sidebar navigation tree.

```
SUMMARY.md  ────────────────▶  Left Sidebar
```

Every item you list in `SUMMARY.md` appears in the sidebar. Items not listed there will **not** appear, even if the files exist in the repository.

## Sidebar Structure

The sidebar supports several levels of hierarchy:

```
📁 Section Heading (non-clickable label)
  📄 Top-level page
    📄 Nested page (child)
      📄 Deeply nested page (grandchild)
  📄 Another top-level page
```

### Section Headings

Section headings are created using `##` in `SUMMARY.md`. They appear as bold, non-clickable labels that group related pages together.

```markdown
## Getting Started        ← Section heading (bold, not a link)

* [Overview](getting-started/README.md)
* [Installation](getting-started/installation.md)
```

### Nested Pages

Pages are nested using **2-space indentation** in `SUMMARY.md`:

```markdown
* [Getting Started](getting-started/README.md)
  * [Installation](getting-started/installation.md)   ← Child page
  * [Quick Start](getting-started/quick-start.md)     ← Child page
    * [Step One](getting-started/step-one.md)         ← Grandchild page
```

## Guidelines for Clear Left Navigation

Follow these guidelines to create a sidebar that users love:

### 1. Use Descriptive, Short Labels

Sidebar labels must fit in a narrow column. Keep them concise:

| ✅ Good | ❌ Too Long |
|---|---|
| Installation | How to Install the Application |
| API Reference | Complete API Reference Guide |
| Quick Start | Getting Started Quickly with the Platform |

### 2. Group Logically with Section Headings

Group related pages under descriptive headings:

```markdown
## Basics
* [Introduction](intro.md)
* [Core Concepts](concepts.md)

## Advanced
* [Configuration](config.md)
* [Performance Tuning](performance.md)
```

### 3. Order from Simple to Complex

Always order pages from beginner to advanced:

1. Overview / Introduction
2. Installation / Setup
3. Basic usage
4. Advanced features
5. Reference / API

### 4. Limit Nesting Depth

| Nesting Level | Recommendation |
|---|---|
| 1 level (top-level pages) | ✅ Always fine |
| 2 levels (one indent) | ✅ Recommended maximum for most docs |
| 3 levels (two indents) | ⚠️ Use sparingly, only for large docs |
| 4+ levels | ❌ Avoid — confuses readers |

### 5. Use Section Landing Pages

Every folder section should have a `README.md` that serves as the section's landing page. Link to it as the parent item:

```markdown
* [Getting Started](getting-started/README.md)    ← Links to section landing page
  * [Installation](getting-started/installation.md)
  * [Quick Start](getting-started/quick-start.md)
```

## Complete Example

Here's a well-structured `SUMMARY.md` with good left navigation:

```markdown
# Table of Contents

## Introduction
* [Welcome](README.md)

## Getting Started
* [Overview](getting-started/README.md)
  * [Installation](getting-started/installation.md)
  * [Quick Start](getting-started/quick-start.md)

## User Guide
* [Dashboard](guide/dashboard.md)
* [Settings](guide/settings.md)
  * [Account Settings](guide/settings/account.md)
  * [Privacy Settings](guide/settings/privacy.md)

## Developer Reference
* [API Overview](api/README.md)
  * [Authentication](api/auth.md)
  * [Endpoints](api/endpoints.md)

---

* [Changelog](changelog.md)
* [Contributing](contributing.md)
```

---

Next: [Right-Side Sub-Navigation →](right-sidebar.md)
