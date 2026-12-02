# Portivera for Cursor

This repository is the Cursor plugin listing for the hosted Portivera MCP server. It points at the remote server at `https://mcp.portivera.com/mcp`. It does not run a local server and does not contain API keys or connection secrets.

Portivera is a rental-owner bookkeeping app from [Aletheon LLC](https://portivera.com). The main application repository is private; this listing repo exists so Cursor directories can discover the hosted server.

## Install

The one-click **Add to Cursor** button is already live in the signed-in Portivera app, under **Agent connections**. That button uses Cursor's public install deeplink and does not need this listing repo or a directory review.

1. Open [Agent connections](https://app.portivera.com/app?account=connections) while signed in.
2. Click **Add to Cursor**.
3. In Cursor, confirm **Install**, then **Connect**.
4. On the Portivera page, choose **Allow**. Cursor will sign you in with your browser. No connection key is required.

You can also use this web install link (GitHub strips `cursor://` links, so the `https://cursor.com/install-mcp` form is the one to use in a README):

[![Add to Cursor](https://img.shields.io/badge/Add%20to-Cursor-000000?style=flat-square)](https://cursor.com/install-mcp?name=portivera&config=eyJ1cmwiOiJodHRwczovL21jcC5wb3J0aXZlcmEuY29tL21jcCJ9)

That link encodes the same config as the in-app button when browser sign-in is available:

```json
{
  "url": "https://mcp.portivera.com/mcp"
}
```

### Set it up by hand

Create or edit `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project) and add:

```json
{
  "mcpServers": {
    "portivera": {
      "url": "https://mcp.portivera.com/mcp"
    }
  }
}
```

Save the file and restart Cursor, then connect and sign in with your browser when Cursor prompts you.

Connection keys remain supported as a fallback. If you use a key instead of browser sign-in, set `PORTIVERA_MCP_KEY` in your environment and use a Bearer header. Do not put a real key in a shared config file, a README, or an install link. Agent connections are separate from bank and mortgage connections.

## What the tools do

Tools are labeled in the server as read or write. You choose scopes when you approve the browser sign-in: `records:read`, `records:write`, and `transactions:write`.

The Free plan, which is free for now, includes scoped agent connections for **books** tools in your workspace: reading and updating owned-property records such as properties, units, entities, leases, loans, ownership, transactions, and reports. A connection cannot delete an account or property, close reporting periods, upload documents, manage billing, or connect financial accounts.

Pro includes **Planning** MCP tools (property metrics, operating scenarios, and loan paydown). Those Planning tools may stay listed for every account, but they only run when the workspace has the required plan entitlement and is ready.

Portivera does not collect rent, provide a tenant portal, file taxes, or connect bank or property-manager integrations through this MCP server.

## Files in this listing pack

| Path | Purpose |
| --- | --- |
| `.cursor-plugin/plugin.json` | Cursor Plugin manifest for the official Cursor Marketplace |
| `mcp.json` | Root MCP config for the official Marketplace / Cursor Plugin discovery |
| `.mcp.json` | Same MCP config, at the path [cursor.directory](https://cursor.directory/plugins/new) auto-detects |
| `assets/logo.svg` | Square product mark, cropped from the Portivera wordmark |
| `assets/logo-wordmark.svg` | The existing wordmark, included for reference |

No license file is included. A license has not been chosen yet. The official Cursor Marketplace requires an open-source plugin repository, so a license would need to be decided before that submission.
