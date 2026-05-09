# Right-Side Sub-Navigation

The right-side sub-navigation (also called the **on-page table of contents** or **page TOC**) is GitBook's second navigation layer. While the left sidebar helps readers navigate between pages, the right-side TOC helps readers navigate **within** a single long page.

## How It Works

GitBook **automatically generates** the right-side navigation from the headings (`##` and `###`) within a page. No manual configuration is needed — just write well-structured Markdown headings, and GitBook does the rest.

```
## Heading 1      ─────────────────▶  Appears in right TOC
### Sub-heading   ─────────────────▶  Appears indented in right TOC
## Heading 2      ─────────────────▶  Appears in right TOC
```

## When Does It Appear?

The right-side TOC appears automatically when a page:

- Has **2 or more `##` headings**, and
- Is **long enough** to benefit from navigation

For very short pages, GitBook may not show the right TOC even if headings exist.

## Heading Levels in GitBook

| Heading | Markdown | Right TOC? | Usage |
|---|---|---|---|
| Page Title | `# Title` | ❌ Not shown | Use once at top of page |
| Section | `## Section` | ✅ Shown | Major sections of the page |
| Sub-Section | `### Sub-Section` | ✅ Shown (indented) | Sub-topics within a section |
| Minor | `#### Minor` | ❌ Not shown | Fine-grained details |

## Writing Pages with Good Right Navigation

### Page Structure Template

Here is the recommended structure for a page that will have rich right-side navigation:

```markdown
# Page Title

Brief introduction paragraph explaining what this page covers.

## Section One

Content for section one. This heading appears in the right TOC.

### Sub-Section 1.1

More detailed content. This sub-heading appears indented in the right TOC.

### Sub-Section 1.2

Additional details.

## Section Two

Content for section two.

### Sub-Section 2.1

Details about section two, sub-topic one.

### Sub-Section 2.2

Details about section two, sub-topic two.

## Section Three

More content here.

## Summary

Wrap-up or conclusion of the page.
```

## Guidelines for Effective Right Navigation

### 1. Use Consistent Heading Hierarchy

Always use headings in order — never skip levels:

```markdown
# Page Title       ← H1 (one per page)
## Section         ← H2
### Sub-section    ← H3
#### Detail        ← H4 (not in TOC, use sparingly)
```

❌ **Never** do this:
```markdown
# Page Title
#### Skipped levels  ← Jumps from H1 to H4
```

### 2. Write Descriptive Heading Labels

Heading labels appear verbatim in the right TOC. Make them descriptive:

| ✅ Good | ❌ Vague |
|---|---|
| `## Authentication Methods` | `## Methods` |
| `### Using API Keys` | `### Option 1` |
| `## Configuration Options` | `## Config` |

### 3. Keep Sections Focused

Each `##` section should cover one clear topic. If a section becomes very long with many `###` sub-sections, consider splitting it into its own page.

### 4. Balance Page Length

| Page Length | Right TOC | Recommendation |
|---|---|---|
| Very short (< 300 words) | May not appear | Fine for simple topics |
| Medium (300–1500 words) | Appears with main headings | Ideal |
| Long (1500+ words) | Appears with all headings | Split into multiple pages if possible |

## Example: This Page

This very page (`right-sidebar.md`) is an example of a page designed to showcase right-side sub-navigation. Notice how it has:

- A single `# Page Title` at the top
- Multiple `## Section` headings creating right-TOC entries
- `### Sub-section` headings creating indented entries
- Enough content in each section to justify the structure

When you view this page in GitBook, the right side should display a TOC like:

```
On this page
─────────────
How It Works
When Does It Appear?
Heading Levels in GitBook
Writing Pages with Good Right Navigation
  Page Structure Template
Guidelines for Effective Right Navigation
  Use Consistent Heading Hierarchy
  Write Descriptive Heading Labels
  Keep Sections Focused
  Balance Page Length
Example: This Page
```

## Summary

| Feature | Left Sidebar | Right Sub-Navigation |
|---|---|---|
| **Controlled by** | `SUMMARY.md` | Page headings (`##`, `###`) |
| **Scope** | Entire documentation | Single page |
| **Purpose** | Jump between pages | Navigate within a page |
| **Manual config needed** | Yes (`SUMMARY.md`) | No (automatic) |
| **Best for** | Site-wide navigation | Long, detailed pages |

---

Next: [Advanced →](../advanced/README.md)
