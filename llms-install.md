# Install Angelos Routing

This is a hosted MCP server. Do not clone, build or run anything.

1. Add a remote server named `routing` with the URL `https://mcp.enaxia.com/mcp` and the Streamable HTTP transport. In Cline, set `"type": "streamableHttp"`.
2. Ask the user to sign in when the browser opens. There is no API key.
3. To test the connection, call only `quote_route_cost`. It is free. Do not call `optimize_routes` or `submit_routes` as a test, because they use the user's prepaid units.
