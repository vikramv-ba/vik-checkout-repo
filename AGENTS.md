# Agent Instructions

## Confluence Knowledge Agent

When the user asks to read, search, update, create, or sync Confluence documentation, load and follow the `confluence-knowledge-agent` skill.

### Atlassian MCP defaults

Replace placeholders with your site values to skip repeated discovery:

- **cloudId:** `https://YOURSITE.atlassian.net`
- **defaultConfluenceSpaceKey:** `YOUR_SPACE_KEY`
- **defaultConfluenceSpaceId:** `"123456"`
- **glossaryPageId:** `"789012"` (optional — primary glossary page)
- **searchLimit:** `10` (max results for search/CQL)

### Behavior rules

- **MUST** use `contentFormat="html"` when editing existing rich Confluence pages
- **MUST** fetch current page content before any `updateConfluencePage` call
- **MUST** present a change plan and get user approval before writes (unless user explicitly requests immediate update)
- **MUST** include a `versionMessage` on every page update
- **MUST** cite Confluence page URLs when answering from documentation
- **SHOULD** discover related pages via hierarchy, links, and CQL before multi-page syncs
- **SHOULD** use `search` (Rovo) first for broad discovery, then `searchConfluenceUsingCql` for scoped queries

### MCP server

Connect to the Atlassian MCP server defined in `.mcp.json`. All Confluence tools are invoked via `CallMcpTool` with `server: "Atlassian"`.

### Example triggers

- "Search Confluence for cart glossary terms"
- "Update the glossary page with new definitions"
- "What do our docs say about side cart?"
- "Sync this markdown file to Confluence"
- "Keep related pages in sync after updating the glossary"
