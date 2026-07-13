# Confluence HTML+ Editing Guide

Use `contentFormat="html"` for all `updateConfluencePage` edits on pages with existing rich content.

## Workflow

1. `getConfluencePage(..., contentFormat="html")` → save full body string
2. Edit the string programmatically (replace section, append block, update table cell)
3. `updateConfluencePage(..., body=fullBody, contentFormat="html")`

The body parameter must be the **entire** page, not a diff or fragment.

## Standard HTML

```html
<h1>Page Title</h1>
<p>Paragraph text.</p>
<h2>Section</h2>
<ul>
  <li>Item one</li>
</ul>
<ol>
  <li>Step one</li>
</ol>
<table>
  <thead><tr><th>Term</th><th>Definition</th></tr></thead>
  <tbody><tr><td>Cart</td><td>Checkout page</td></tr></tbody>
</table>
<a href="https://yoursite.atlassian.net/wiki/spaces/ENG/pages/123">Link</a>
<pre><code class="language-python">print("hello")</code></pre>
```

## Confluence HTML+ (data-type nodes)

Use `data-type` attributes, not CSS classes:

| Element | HTML |
|---|---|
| Info panel | `<div data-type="panel-info"><p>Note text</p></div>` |
| Warning panel | `<div data-type="panel-warning"><p>Warning</p></div>` |
| Status lozenge | `<span data-type="status" data-color="green">Done</span>` |
| Task list | `<ul data-type="task-list"><li data-type="task-item"><input type="checkbox"> Task</li></ul>` |
| Expand | `<details><summary>Title</summary><p>Hidden content</p></details>` |
| Date | `<time datetime="2026-07-13">13 Jul 2026</time>` |
| Mention | `<span data-type="mention" data-user-id="ACCOUNT_ID">@Name</span>` |

## ID Preservation Rules

| Rule | Detail |
|---|---|
| `data-local-id` | **Preserve** on existing nodes when editing. **Omit** on newly added nodes. |
| `data-id`, `data-collection`, `data-media-id` | **Copy only** from fetched content — never invent |
| `data-user-id` | **Copy only** from existing mentions |
| Macros | Use `data-extension-type="com.atlassian.confluence.macro.core"` — never `<ac:structured-macro>` |

## ADF Nesting Constraints

Invalid nesting causes API rejection. Avoid:

- Headings inside list items
- Tables inside panels
- Panels inside panels
- Normal expand inside table cells (use `<details data-type="nested-expand">` instead)
- Task/decision items containing block elements

**Safe append pattern** — add new content after the last top-level block:

```html
<!-- existing content unchanged -->
<h2>New Section — 2026-07-13</h2>
<p>New content here.</p>
```

## Table Edits

To add a glossary row, insert a `<tr>` inside `<tbody>`:

```html
<tr>
  <td>GL-006</td>
  <td>Marketplace SKU</td>
  <td>Third-party seller inventory unit</td>
</tr>
```

Preserve table attributes: `data-layout`, `data-number-column`, `data-colwidth` on cells.

## Error Recovery

If `updateConfluencePage` returns a validation error:

1. Read the error message for the offending node
2. Fix nesting or remove invalid attributes
3. Retry with corrected full body

Do not fall back to markdown if the original page used HTML macros — you will lose formatting.

## Simple New Pages

For brand-new pages without macros, `contentFormat="markdown"` is acceptable:

```markdown
# Cart API Reference

## Endpoints

- `GET /cart` — fetch cart
```
