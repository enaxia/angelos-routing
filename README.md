# Angelos Routing

Delivery route planner for Dubai and the whole UAE, as a hosted MCP server. Give it your vehicles and stops as coordinates. It returns each vehicle's stop order, arrival times, driving time, distance and Google Maps links.

Server address: `https://mcp.enaxia.com/mcp` (Streamable HTTP, OAuth sign-in, no API key)

There is nothing to install. This repository holds the connection files and setup steps. The server itself is run by [Enaxia](https://enaxia.com) and its code is not public.

## Connect

| Client | How |
| --- | --- |
| Claude Code | `claude mcp add --transport http routing https://mcp.enaxia.com/mcp`, then `/mcp` |
| Codex | `codex mcp add routing --url https://mcp.enaxia.com/mcp`, then `codex mcp login routing` |
| OpenCode | `opencode mcp add routing --url https://mcp.enaxia.com/mcp`, then `opencode mcp auth routing` |
| Gemini CLI | `gemini extensions install https://github.com/enaxia/angelos-routing` |
| Claude, ChatGPT, Grok, Cursor, VS Code, n8n | [Step-by-step guide](https://enaxia.com/docs/connect/) |

Clients that read `mcp.json`:

```json
{
  "mcpServers": {
    "routing": {
      "url": "https://mcp.enaxia.com/mcp"
    }
  }
}
```

Your browser opens on first use so that you can sign in.

## Try it

This price check is free and plans nothing:

> What would one van from 25.1307, 55.2277 to 25.1972, 55.2744 and 25.0805, 55.1403 cost in units? Don't plan it yet.

This one plans a route and uses units:

> Plan 2 vans from 25.2048,55.2708 to 25.1972,55.2744; 25.2532,55.3657; 25.0805,55.1403; 25.1124,55.1390.

## What it does

- Plans up to 200 stops and 20 vehicles in one request, or 100 to 1,000 stops as a background job.
- Respects time windows, vehicle capacity, driver shifts, breaks, skills and service times.
- Lists every stop it could not fit, with a reason.
- Returns the plan as CSV if you ask for it.

## Limits

- UAE locations only, as coordinates. It does not look up addresses.
- Driving times are estimates for cars, without live traffic or rules for vehicle height, weight or hazardous loads.
- Public beta. Planning uses prepaid units, and new accounts start with none. See [prices](https://enaxia.com/solutions/routing/).

## Links

[Docs](https://enaxia.com/docs/) · [Privacy](https://enaxia.com/privacy/) · [Service terms](https://enaxia.com/solutions/routing/service-terms/) · [Contact](https://enaxia.com/contact/)

Routing data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL). The files in this repository are under the MIT License. The hosted service has its own terms.
