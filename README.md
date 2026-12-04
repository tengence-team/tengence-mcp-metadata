# Tengence MCP Server

Public metadata and documentation for the **Tengence MCP** remote server.

This repository intentionally contains **no source code**: the server implementation
stays private. What you find here is what MCP directories, registries and audit
teams need to discover and verify the service — the server metadata, the endpoint
contract, and the legal documents.

- **Endpoint**: `https://mcp.tengence.com/mcp`
- **Transport**: Streamable HTTP (stateless)
- **Auth**: OAuth 2.1 with PKCE, dynamic client registration (RFC 7591)
- **Protocol versions**: `2025-06-18` (initialize handshake) and `2026-07-28` (per-request envelope)
- **Server Card**: `https://mcp.tengence.com/mcp/server-card`
- **Registry name**: `com.tengence/mcp`

## What it does

Tengence MCP connects an AI client to the Tengence platform: site search,
insight analytics, data integration and console operations for e-commerce
sites and brands. Twelve task-oriented tools cover roughly 145 backend
operations; `operation` selects a sub-operation, and read, write and delete
are kept in separate tools.

| Tool | Side effect | Purpose |
| --- | --- | --- |
| `tengence_query` | read | Search documents in a synced application |
| `tengence_status` | read | Service self-check, payment and provisioning status |
| `tengence_billing` | read | Products, orders, bills, balance, transactions |
| `tengence_dataset_read` | read | Datasets, connectivity, integration applications |
| `tengence_search_read` | read | Search applications, indexes, debugging, rules |
| `tengence_insight_read` | read | Insight applications and analysis domains |
| `tengence_console` | read | Public config, feature flags, bindings, feedback |
| `tengence_setup` | write | Create/configure applications, import, bind, start/stop |
| `tengence_rule` | write | QP and rerank rule writes |
| `tengence_push` | write | Push records into an integration dataset |
| `tengence_delete` | irreversible | Delete, rebuild index, rotate keys, unbind |
| `tengence_onboarding` | write (guided) | New-user onboarding, free tier only |

## Connect a client

Any MCP client that supports remote HTTP servers and OAuth works. Minimal configuration:

```json
{
  "mcpServers": {
    "tengence": {
      "url": "https://mcp.tengence.com/mcp"
    }
  }
}
```

The client discovers the authorization server from
`/.well-known/oauth-protected-resource`, registers itself, and completes the
authorization code + PKCE flow in the browser. No API key is pasted.

Detailed per-client instructions: <https://www.tengence.com/en/mcp#quickstart>

## Data handling

The server is stateless: no session store, no server-side credential store.
Data-plane credentials are resolved server-side and are never exposed to the
client. See the privacy policy section **"MCP and AI Client Integrations"** for
what is transmitted, who is the controller, retention, and how to withdraw
authorization.

- Privacy Policy: <https://www.tengence.com/en/privacy-policy>
- Terms of Service: <https://www.tengence.com/en/user-agreement>
- OAuth revocation endpoint: <https://auth.tengence.com/oauth/revoke>

## Files

- `server.json` — metadata for the official MCP Registry (`com.tengence/mcp`)

## Maintainer

Tengence (通智云) — <https://www.tengence.com>
