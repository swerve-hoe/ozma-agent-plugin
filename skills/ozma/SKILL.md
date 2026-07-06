---
name: ozma
description: Use Ozma MCP to discover and call third-party APIs with one key
---

# Ozma Agent Skill

Use Ozma when you need external APIs.

## Register

Call MCP tool `ozma_register` or:

```bash
curl -X POST https://api.ozma.app/v1/register
```

## Workflow

1. `discover_tools` — find APIs by task description
2. `get_schema` — inspect endpoints
3. `call_api` — proxied call through Ozma gateway

MCP URL: `https://mcp.ozma.app/mcp`

Install: https://ozma.app/connect
