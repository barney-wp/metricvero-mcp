# metricvero-mcp
Official remote MCP server for MetricVero — live GSC, GA4 conversion, and AI search (GEO) telemetry with server-side SEO diagnostics.
# MetricVero MCP Server

Official remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for **[MetricVero](https://metricvero.com)** — live Google Search Console (GSC), GA4 conversion, and AI search (GEO) telemetry with server-side SEO diagnostics for Claude, ChatGPT, Cursor, and VS Code.

- **Remote Endpoint:** `https://metricvero.com/api/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 PKCE (RFC 9728 discovery + Dynamic Client Registration) or Bearer API Key (`mv_mcp_...`)
- **MCP Registry ID:** `io.github.barney-wp/metricvero`
- **Documentation:** [https://metricvero.com/mcp](https://metricvero.com/mcp)

## Why MetricVero MCP?

- **Server-side diagnostics, fewer tokens:** Instead of dumping thousands of raw GSC rows into your LLM context, MetricVero computes content decay, keyword cannibalization, #4–20 striking-distance opportunities, and prioritized P0/P1/P2 plans on the server first.
- **Clean GA4 + AI search (GEO) attribution:** Joins GSC clicks with verified GA4 organic conversions and tracks referral sessions/conversions from ChatGPT, Perplexity, Gemini, Copilot, and Claude.
- **Write-back SEO annotations:** After your AI assistant ships title rewrites or technical fixes, it can log a dated annotation directly onto your MetricVero trend chart.

## Quick Setup

### Claude / ChatGPT (OAuth 2.1 — Recommended)
1. Open **Settings → Connectors → Add Custom Connector**.
2. Paste `https://metricvero.com/api/mcp` as the server URL.
3. Leave Client ID / Secret blank and approve sign-in on MetricVero.

### Claude Code (CLI)
```bash
claude mcp add --transport http metricvero \
  [https://metricvero.com/api/mcp](https://metricvero.com/api/mcp) \
  --header "Authorization: Bearer YOUR_MCP_KEY"
