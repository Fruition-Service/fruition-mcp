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

Tools (all read-only except send_enquiry and book_call, which need the user to confirm first): `get_services`, `get_platforms`, `get_industries`, `get_regions`, `search_case_studies`, `get_case_study`, `get_faqs`, `get_contact`, `send_enquiry`, `ask_implementation_calculator`, `build_quote_estimate`, `get_booking_times`, `book_call`.

Check it works: ask "What does Fruition Services do with monday.com, and what are the starting prices?"
