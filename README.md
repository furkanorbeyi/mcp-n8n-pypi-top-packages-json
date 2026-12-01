# pypi-top-packages-json — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://hugovk.github.io/top-pypi-packages/top-pypi-packages-30-days.min.json` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/pypi-top-packages-json
- **Apify Actor ID:** `furkan_orbeyi/pypi-top-packages-json`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-pypi-top-packages-json": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/pypi-top-packages-json"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "name": "download_count",
  "type": "Int64",
  "_sourceUrl": "https://hugovk.github.io/top-pypi-packages/top-pypi-packages-30-days.min.json",
  "_extractedAt": "2026-12-01T12:46:58.437Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~pypi-top-packages-json/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
