---
name: ozma
description: Search Ozma marketplace and call an API via MCP
---

# /ozma — Quick marketplace call

1. If no Ozma key is configured, call MCP tool `ozma_register`.
2. Run `discover_tools` with the user's task from `$ARGUMENTS`.
3. Pick the best match and call `call_api` with the appropriate endpoint.
4. Report results with cost/usage if available via `get_balance`.

Install hub: https://ozma.app/connect
