# Related Page Discovery

When updating one Confluence page, find related pages that may need the same change.

## Discovery Layers

### Layer 1: Page hierarchy

```
getConfluencePageDescendants(cloudId, pageId, depth=2, limit=50)
```

| Relationship | Action |
|---|---|
| Parent | May need index/link update when creating child |
| Siblings | May share terminology or overlap |
| Children | Often detail pages that inherit parent definitions |

Also fetch the parent via the page metadata returned by `getConfluencePage` (look for parent id in response).

### Layer 2: Internal links

Parse the fetched HTML body for wiki links:

- `/wiki/spaces/[SPACE]/pages/[PAGE_ID]/`
- `/wiki/x/[TINY_LINK_ID]`
- `data-card-appearance="inline"` smart links

Fetch each linked page if the topic overlaps with the planned edit.

### Layer 3: Topical search in same space

After identifying the space key from the primary page:

```
searchConfluenceUsingCql(
  cql="space = CART AND text ~ \"guest cart\" AND type = page AND id != 123456"
)
```

Replace the term and exclude the primary page id.

### Layer 4: Labels and ancestors

If the page has labels (from search metadata):

```
searchConfluenceUsingCql(
  cql="label = glossary AND space = CART AND type = page"
)
```

For all pages under a documentation root:

```
searchConfluenceUsingCql(
  cql="ancestor = 123456789 AND type = page"
)
```

## Ranking Related Pages

Score candidates for the user plan:

| Signal | Weight |
|---|---|
| Exact term appears in title | High |
| Term appears in body | Medium |
| Linked from primary page | High |
| Child of primary page | Medium |
| Same label | Medium |
| Not modified in 2+ years | Deprioritize |

Present top 3–5 related pages in the update plan. Do not auto-update more than the user approved.

## Consistency Rules

When updating terminology across pages:

1. Pick **canonical wording** from the primary/glossary page
2. Use identical definition text where pages duplicate glossary entries
3. Add cross-links rather than duplicating long content
4. Record which pages were updated vs reviewed-only in the final summary

## Comments as Signals

Open inline comments may indicate stale content:

```
getConfluencePageInlineComments(pageId, resolutionStatus="open")
```

Mention unresolved inline threads in the update plan — fixing the underlying text may resolve them.
