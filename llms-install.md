# Fruition Services MCP: install for Cline and other agents

Fruition Services is a remote MCP server. There is nothing to clone, build or install, and no API key.

Add this to the Cline MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "fruition": {
      "url": "https://www.fruitionservices.io/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

Tools (all read-only): `get_services`, `get_platforms`, `get_industries`, `get_regions`, `search_case_studies`, `get_case_study`, `get_faqs`, `get_contact`.

Check it works: ask "Which monday.com implementation partner works with construction companies in Australia?"
