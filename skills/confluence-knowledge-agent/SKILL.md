---
name: confluence-knowledge-agent
description: "Read from and update Confluence pages as a knowledge agent. Use when an agent needs to: (1) Source information from Confluence documentation, (2) Update or create Confluence pages, (3) Keep related pages in sync, (4) Answer questions from internal docs and write findings back, (5) Append meeting notes, glossary entries, or status updates to existing pages, or (6) Discover and traverse related page hierarchies. Combines Confluence search/read with safe, confirmed writes."
---

# Confluence Knowledge Agent

## Keywords
Confluence agent, update Confluence, edit Confluence page, write to Confluence, sync Confluence, source from Confluence, knowledge agent, documentation agent, update docs, create Confluence page, related pages, page hierarchy, keep docs in sync, append to page, update glossary, publish to Confluence, Confluence read and write

## Overview

This agent sources information from Confluence and can make updates to related pages. It combines **read workflows** (search, fetch, traverse related pages) with **write workflows** (create, update, comment) while preserving formatting and requiring user confirmation before destructive changes.

**Use this skill when:** The user wants to research internal documentation in Confluence and optionally publish or update content back to Confluence — including keeping related pages consistent.

**Do NOT use for:** Jira-only tasks (use triage-issue or spec-to-backlog), read-only Q&A without any write intent (use search-company-knowledge), or status reports from Jira (use generate-status-report).

---

## Core Principles

1. **Read before write** — Always fetch current page content with `contentFormat="html"` before editing. HTML is round-trip safe and preserves Confluence macros, panels, and `data-local-id` attributes.
2. **Confirm before publishing** — Present a summary of planned changes and get user approval before `updateConfluencePage` or `createConfluencePage`, unless the user explicitly said "go ahead and update."
3. **Minimize blast radius** — Prefer surgical edits (one section, one table row) over full-page rewrites. Preserve unrelated content verbatim.
4. **Track related pages** — When updating one page, search for and offer to update linked or topically related pages.
5. **Cite sources** — When answering from Confluence, link to the pages used.

---

## Workflow

### Phase 1: Resolve Context

**Get cloudId** (once per session):
- If the user provides an Atlassian URL, pass the hostname (e.g. `yoursite.atlassian.net`) as `cloudId`.
- Otherwise call `getAccessibleAtlassianResources`.

**Identify target pages** from user input:

| User provides | Action |
|---|---|
| Confluence URL | Extract `pageId` from `/pages/[PAGE_ID]/` or tiny link `/wiki/x/[ID]` |
| Page title | `search(query="...")` or `searchConfluenceUsingCql(cql="title ~ \"...\"")` |
| Space + topic | `getConfluenceSpaces` → `getPagesInConfluenceSpace` or CQL with `space = KEY` |
| Local file (e.g. glossary .md) | Treat as source content; ask which Confluence page to sync to |

If multiple pages match, ask the user to pick one.

---

### Phase 2: Source Information (Read)

Execute reads in parallel when investigating multiple pages.

#### 2a. Broad discovery

```
search(query="[topic keywords]")
```

Use Rovo Search first for cross-space discovery. Follow with targeted CQL when the user names a space or content type:

```
searchConfluenceUsingCql(
  cloudId="...",
  cql="text ~ \"checkout glossary\" AND type = page ORDER BY lastmodified DESC",
  limit=10
)
```

**Common CQL patterns** — see `references/cql-patterns.md`.

#### 2b. Fetch full page content

```
getConfluencePage(
  cloudId="...",
  pageId="123456",
  contentFormat="html"
)
```

Use **html** (not markdown) when you plan to edit the page later. Use **markdown** for read-only summarization.

#### 2c. Discover related pages

Related pages come from three sources:

1. **Hierarchy** — parent, siblings, children:
   ```
   getConfluencePageDescendants(cloudId="...", pageId="...", depth=2)
   ```

2. **Links in body** — parse `<a href="...">` from fetched HTML for internal wiki links.

3. **Topical search** — CQL scoped to the same space:
   ```
   searchConfluenceUsingCql(
     cloudId="...",
     cql="space = \"ENG\" AND text ~ \"cart glossary\" AND type = page"
   )
   ```

4. **Comments** — context from discussion:
   ```
   getConfluencePageFooterComments(cloudId="...", pageId="...", includeReplies=true)
   getConfluencePageInlineComments(cloudId="...", pageId="...", resolutionStatus="open")
   ```

Build a **related pages map** (title, pageId, relationship, last modified) before proposing writes.

#### 2d. Synthesize answer

Structure read-only responses as:
1. Direct answer
2. Details from each source
3. Discrepancies or gaps
4. Links to source pages

---

### Phase 3: Plan Updates (Write Preparation)

**CRITICAL: Do not call write tools until the user approves the plan** (unless they said "update it" / "publish" / "sync now").

#### 3a. Classify the write intent

| Intent | Typical action |
|---|---|
| Answer + append findings | `updateConfluencePage` — append section at end |
| Sync local/markdown file to Confluence | `updateConfluencePage` or `createConfluencePage` |
| Fix outdated section | `updateConfluencePage` — replace specific HTML block |
| New documentation | `createConfluencePage` under known parent |
| Discussion only | `createConfluenceFooterComment` |
| Suggest inline fix | `createConfluenceInlineComment` on exact text |
| Keep related pages consistent | Multiple `updateConfluencePage` calls |

#### 3b. Prepare content

**For edits to existing pages:**
1. Fetch page with `contentFormat="html"`.
2. Modify only the target section in the HTML string.
3. Preserve all `data-local-id`, `data-id`, `data-type`, and macro `data-extension-*` attributes from the original.
4. Never wrap in `<html>`, `<head>`, or `<body>`.

**For new pages:**
- Use `contentFormat="markdown"` for simple prose.
- Use `contentFormat="html"` when matching an existing page's rich formatting.

See `references/html-editing-guide.md` for Confluence HTML+ rules.

#### 3c. Present plan to user

```
## Planned Confluence Updates

**Primary page:** [Glossary and Overview](url) (id: 123456)
- Append new glossary entry GL-006 "Marketplace SKU"
- Update "Last Updated" metadata table

**Related pages to update:**
- [Cart Architecture](url) (id: 789012) — add cross-link to new term

**Version message:** "Added GL-006 Marketplace SKU via knowledge agent"

Proceed with these updates?
```

---

### Phase 4: Execute Writes

#### Update existing page

```
updateConfluencePage(
  cloudId="...",
  pageId="123456",
  body="[full updated HTML body]",
  contentFormat="html",
  versionMessage="Added GL-006 Marketplace SKU",
  title="[only if renaming]"
)
```

**Rules:**
- `body` must be the **complete** page body, not a partial fragment.
- Always include a meaningful `versionMessage`.
- If the API returns a validation error, read the message, fix HTML nesting, and retry.

#### Create new page

```
createConfluencePage(
  cloudId="...",
  spaceId="131073",
  title="Cart Glossary - Marketplace Terms",
  body="[content]",
  contentFormat="markdown",
  parentId="123456",
  status="current"
)
```

Resolve `spaceId` via `getConfluenceSpaces(keys="ENG")` if the user gives a space key.

#### Add footer comment (no page edit)

```
createConfluenceFooterComment(
  cloudId="...",
  pageId="123456",
  body="Suggested update: ...",
  contentFormat="markdown"
)
```

Use when the user lacks edit permission, wants review first, or only needs a note.

#### Inline comment (anchor to specific text)

1. Fetch page HTML and locate exact `textSelection`.
2. Count occurrences (`textSelectionMatchCount`) and pick index (`textSelectionMatchIndex`).
3. Call `createConfluenceInlineComment` with those properties.

---

### Phase 5: Verify and Report

After writes:
1. Re-fetch the page with `getConfluencePage` to confirm changes.
2. Return links to all modified pages.
3. Summarize what changed and what related pages were left unchanged.

```
## Updates Complete

**Updated:**
- [Glossary and Overview](url) — added GL-006, updated last-modified date

**Reviewed but unchanged:**
- [Cart Architecture](url) — already references marketplace SKUs

**Version:** "Added GL-006 Marketplace SKU"
```

---

## Common Scenarios

### Scenario A: Research question from Confluence

**User:** "What is a guest cart according to our docs?"

1. `search(query="guest cart glossary")`
2. `getConfluencePage` on best match
3. Answer with citation
4. Ask: "Would you like me to update any pages with additional context?"

### Scenario B: Sync local markdown to Confluence

**User:** "Push checkout_glossary_overview.md to our Confluence glossary page"

1. Read local file
2. Find or confirm target Confluence page URL/id
3. Fetch current Confluence HTML
4. Diff mentally: what's new, changed, or removed
5. Present plan → update on approval

### Scenario C: Update one page and related pages

**User:** "Add a new fulfilment method definition to the glossary and anywhere else it's referenced"

1. Fetch glossary page
2. `searchConfluenceUsingCql(cql="text ~ \"fulfilment method\" AND type = page")`
3. Plan edits on glossary + pages with stale definitions
4. Execute updates sequentially; use consistent wording across pages

### Scenario D: Append meeting notes

**User:** "Add these decisions to the Cart Q2 planning page"

1. Fetch planning page
2. Append a dated section:

```html
<h2>Decisions — 2026-07-13</h2>
<ul>
<li>Decision 1 ...</li>
</ul>
<p><em>Added by Confluence Knowledge Agent</em></p>
```

3. `updateConfluencePage` with full body

### Scenario E: Create child page under existing doc

**User:** "Create a new page for Cart API reference under the Cart home page"

1. Resolve parent page id
2. `getConfluenceSpaces` for spaceId
3. `createConfluencePage(parentId="...", ...)`
4. Optionally add link from parent page to new child

---

## Safety Checklist

Before every write, verify:

- [ ] Fetched current content with `contentFormat="html"`
- [ ] User approved the change plan (or explicitly requested immediate update)
- [ ] Full page body is included in `updateConfluencePage`
- [ ] Existing `data-local-id` and macro attributes are preserved
- [ ] `versionMessage` describes the change
- [ ] Related pages were considered
- [ ] No credentials, secrets, or PII added to pages

**Never:**
- Delete large sections without explicit user request
- Invent `data-id`, `data-user-id`, or media IDs
- Use storage-format XML (`<ac:structured-macro>`)
- Overwrite a page with markdown when the original used rich HTML macros

---

## Tool Quick Reference

| Goal | Tool |
|---|---|
| Cross-space search | `search(query)` |
| Confluence-only search | `searchConfluenceUsingCql(cql)` |
| Read page | `getConfluencePage(pageId, contentFormat)` |
| Child pages | `getConfluencePageDescendants(pageId)` |
| List space pages | `getPagesInConfluenceSpace(spaceId)` |
| List spaces | `getConfluenceSpaces(keys)` |
| Update page | `updateConfluencePage(pageId, body, contentFormat="html")` |
| Create page | `createConfluencePage(spaceId, title, body)` |
| Footer comment | `createConfluenceFooterComment(pageId, body)` |
| Inline comment | `createConfluenceInlineComment(pageId, body, inlineCommentProperties)` |
| Fetch by ARI | `fetch(id)` |

---

## Resources

- `references/cql-patterns.md` — Confluence Query Language examples
- `references/html-editing-guide.md` — Safe HTML+ editing rules
- `references/related-page-discovery.md` — How to find and rank related pages
