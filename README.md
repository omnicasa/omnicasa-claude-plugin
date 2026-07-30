# Omnicasa Claude Code Plugin

Connects Claude Code to the [Omnicasa MCP Server](https://github.com/omnicasa/Omnicasa-MCP-Server) hosted at `https://mcp.omnicasa.com`.

Once installed, Claude gets access to the Omnicasa tool catalogue:

| Tool | Description |
|------|-------------|
| `get_current_user_info` | Get authenticated user info |
| `list_users` | List users with filtering |
| `list_properties` | Search properties with pagination |
| `get_property_preview` | Get property details by ID |
| `list_appointments` | List appointments by date range |
| `get_appointment` | Get appointment by ID |
| `lookup_data` | Fetch lookup/reference data |

## Installation

In Claude Code:

```
/plugin marketplace add omnicasa/omnicasa-claude-plugin
/plugin install omnicasa@omnicasa
```

Then authenticate (one-time, opens your browser to sign in with your Omnicasa account):

```
/mcp
```

Select **omnicasa** and choose **Authenticate**. Claude Code discovers the OAuth2 server (Ory Hydra) automatically via the MCP server's `/.well-known/oauth-protected-resource` metadata and uses PKCE + dynamic client registration — no API keys or environment variables required.

## How it works

- `.claude-plugin/plugin.json` — plugin manifest.
- `.mcp.json` — declares the remote MCP server (`type: http`, streamable HTTP transport at `https://mcp.omnicasa.com/mcp`).
- `.claude-plugin/marketplace.json` — makes this repo directly installable as a marketplace.

## Local development / testing

```bash
# Validate manifest + marketplace schema
claude plugin validate .

# Run a session with the plugin loaded from disk
claude --plugin-dir .
```

Or inside Claude Code:

```
/plugin marketplace add /path/to/this/repo
/plugin install omnicasa@omnicasa
```

## Updating

Bump `version` in `.claude-plugin/plugin.json`, commit, and push. Users pick up the new version with:

```
/plugin marketplace update omnicasa
```
