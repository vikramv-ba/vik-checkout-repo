# Confluence Knowledge Agent

This repository includes a Cursor agent skill that **sources information from Confluence** and **updates related Confluence pages** using the [Atlassian Rovo MCP Server](https://github.com/atlassian/atlassian-mcp-server).

## What it does

- **Read:** Search Confluence (Rovo + CQL), fetch pages, traverse hierarchies, read comments
- **Write:** Update pages, create pages, add footer/inline comments
- **Relate:** Discover linked and topically related pages when syncing changes
- **Safety:** Confirms edits before publishing; preserves HTML formatting on updates

## Setup

### 1. Install the Atlassian MCP server in Cursor

The plugin ships `.mcp.json` pointing at Atlassian's hosted MCP endpoint. In Cursor:

1. Open **Settings → MCP** (or install the [Atlassian marketplace plugin](https://cursor.com/marketplace/atlassian))
2. Ensure the **Atlassian** MCP server is connected and authenticated (OAuth)

### 2. Enable the skill

Install this folder as a Cursor plugin, or copy `skills/confluence-knowledge-agent/` into your project's `.cursor/skills/` directory.

### 3. Configure defaults (optional)

Edit `AGENTS.md` with your site hostname, default Confluence space, and glossary page id to reduce discovery calls.

## Usage examples

Ask the agent in natural language:

| Request | Behavior |
|---|---|
| "What does our Confluence glossary say about guest cart?" | Search + read + cited answer |
| "Update the Cart glossary page with GL-006 from checkout_glossary_overview.md" | Diff local file vs Confluence, plan, update on approval |
| "Add these meeting notes to the Q2 planning page" | Append section to existing page |
| "Create a new API reference page under Cart Home" | `createConfluencePage` with parent |
| "Find all pages that mention fulfilment method and update the definition" | Multi-page read, plan, coordinated writes |

The agent loads the `confluence-knowledge-agent` skill automatically when your request involves reading or writing Confluence documentation.

## Repository contents

```
skills/confluence-knowledge-agent/
  SKILL.md                          # Main agent workflow
  references/
    cql-patterns.md                 # Confluence search queries
    html-editing-guide.md           # Safe page edit rules
    related-page-discovery.md       # Finding linked pages
.cursor-plugin/plugin.json          # Cursor plugin manifest
.mcp.json                           # Atlassian MCP connection
AGENTS.md                           # Per-site defaults for the agent
```

## Local reference files

This repo also contains local documentation that can be synced to Confluence:

- `checkout_glossary_overview.md` — Cart glossary and terminology
- `cart_assets.md` — Cart-related assets reference

Example: *"Sync checkout_glossary_overview.md to our Confluence glossary page."*

## Security

The agent acts with **your** Confluence permissions. It will ask for confirmation before updating pages. Review planned changes before approving writes.

See [Atlassian MCP security guidance](https://www.atlassian.com/blog/artificial-intelligence/mcp-risk-awareness).
