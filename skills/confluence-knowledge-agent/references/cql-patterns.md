# Confluence CQL Patterns

Use with `searchConfluenceUsingCql`. CQL is **not** JQL — use only Confluence fields.

## Basics

| Field | Example |
|---|---|
| `title` | `title ~ "glossary"` |
| `text` | `text ~ "guest cart"` |
| `space` | `space = ENG` (use key, not display name) |
| `type` | `type = page` or `type = blogpost` |
| `creator` | `creator = currentUser()` |
| `lastmodified` | `lastmodified >= now("-30d")` |
| `ancestor` | `ancestor = 123456` (pages under a parent) |
| `label` | `label = architecture` |

Combine with `AND` / `OR`. Escape inner quotes: `title ~ "Q2 \"planning\" review"`.

## Common Queries

**Find documentation by topic:**
```
text ~ "checkout" AND type = page ORDER BY lastmodified DESC
```

**Pages in a space:**
```
space = ENG AND type = page ORDER BY title ASC
```

**Recently updated team docs:**
```
space = PRODUCT AND lastmodified >= now("-7d") AND type = page
```

**Pages under a parent (hierarchy):**
```
ancestor = 123456789 AND type = page
```

**Title exact-ish match:**
```
title ~ "Glossary and Overview" AND type = page
```

**Space by display name (when key unknown):**
```
space.title ~ "Engineering" AND type = page
```

**Content mentioning a term in one space:**
```
space = CART AND text ~ "fulfilment method" AND type = page
```

## Pagination

Default limit is 25; max 250. Use `cursor` from previous response for next page.

## When to Prefer Rovo `search` vs CQL

| Use `search` | Use `searchConfluenceUsingCql` |
|---|---|
| Unknown space | User specified a space key |
| Broad topic discovery | Need `ancestor`, `label`, or date filters |
| First pass | Precise structural queries |
