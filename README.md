# Omnicasa for Claude

Work with your Omnicasa data in Claude, in plain language: check your agenda, look up properties and contacts, create tasks or prepare a message.

The plugin connects Claude to the Omnicasa MCP server at `https://mcp.omnicasa.com/mcp`. You sign in with your own Omnicasa account, and Claude never sees your password. It works in Claude on the web, the desktop app, Cowork and Claude Code.

Full help, also in Dutch and French: https://omnicasa.com/ai-support

## What you can do

| Area | What Claude can do |
|------|--------------------|
| Agenda | List, open, create, update and delete appointments. Private appointments of colleagues stay private. |
| Properties | Search and open properties, create and edit them, and work with pictures, rooms, documents, videos, portals, costs, construction, finance and administration details. Delete a property. |
| Contacts | Search and open contacts, create, edit and delete them, and see their relations, documents, history and proposals. |
| Tasks | List, open, create, update and delete tasks. |
| Messages | List message templates and types, preview a message, send it and check its status. |
| Search and reference data | Global search, the users of your office and lookup lists (property types, statuses and so on). Upload files to a property or contact. |

Claude can change data and send messages for you. Read what it is about to do before you approve it: a deleted item or a sent message can't be undone.

## Skills

The plugin adds three skills on top of the connection:

- **omnicasa-basics**: how Claude works in Omnicasa: lookup values, required fields, confirming changes, the send flow for messages and document links.
- **daily-briefing**: your day at a glance: the agenda grouped by property visit, plus due and overdue tasks.
- **listing-texts**: write or translate a property's ad text and description in Dutch, French and English from its own data, and save them after you approve.

## Example prompts

- "What's on my agenda tomorrow? Split it into morning and afternoon."
- "Write a Dutch and French ad text for property 12345."
- "Find houses for sale in Ghent under €450,000 with at least 3 bedrooms."
- "Create a task for me to call back the buyer of property 12345 on Friday."
- "Prepare an email to the owner of property 12345 with our visit confirmation template. Show me a preview before you send it."

## Installation

### Claude (web, desktop and Cowork)

1. Click **Customize** in the left sidebar.
2. Go to **Plugins**, click **Add** and choose **Add marketplace**.
3. Choose **Add from repository**, enter `omnicasa/omnicasa-claude-plugin` and click **Sync**.
4. Install the **Omnicasa** plugin with the **+** icon.
5. Open the plugin, go to **Connectors** and click **Connect**.
6. Sign in with your Omnicasa email and password. You are sent back to Claude.

### Claude Code

```
/plugin marketplace add omnicasa/omnicasa-claude-plugin
/plugin install omnicasa@omnicasa
```

Then run `/mcp`, select **omnicasa** and choose **Authenticate**. Your browser opens to sign in with your Omnicasa account. Claude Code finds the sign-in server through the MCP server's OAuth metadata, so you don't need API keys or environment variables.

### Other AI assistants

Any assistant that supports remote MCP servers with OAuth sign-in can connect to `https://mcp.omnicasa.com/mcp`.

## Your data and privacy

- **Sign-in:** you sign in on an Omnicasa page (OAuth). Claude gets a token for your account, not your password. You can disconnect at any time in Claude's connector settings.
- **What Claude sees:** only the Omnicasa data it requests to answer your question, with the rights of your own Omnicasa user.
- **What Anthropic does with it:** that falls under Anthropic's own privacy terms for Claude.
- **What Omnicasa logs:** we record which action was used, whether it worked and how long it took, which assistant made the request, and your Omnicasa user and office. We don't record what you search for, the records Claude reads or changes, or the content of your messages. This usage data is stored with PostHog in the EU.
- **Privacy statement:** https://omnicasa.com/privacy-statement

## Troubleshooting

**"Your office doesn't have access to Omnicasa in this AI assistant yet"**
Your office isn't enabled for the connector yet. Request access at https://omnicasa.com/ai-early-access. Once your office is enabled it works within a minute; you don't need to reconnect.

**Claude doesn't use Omnicasa**
Check that the Omnicasa connector is on for this chat (**+** icon, then **Connectors**). Mentioning Omnicasa in your question also helps.

**Sign-in fails or keeps asking to sign in**
Disconnect Omnicasa in the connector settings and connect again. In Claude Code, run `/mcp`, select **omnicasa** and authenticate again. Check that you can sign in to Omnicasa itself with the same email and password.

**I don't see a colleague's appointment**
Private appointments are only visible to the people who can see them in Omnicasa. Claude follows the same rule.

## Support

See https://omnicasa.com/ai-support, email support@omnicasa.com or use https://omnicasa.com/contact-support. Tell us you're using Claude and, if possible, the question you asked.

## How this plugin works

- `.claude-plugin/plugin.json`: plugin manifest.
- `skills/`: the three skills above, one folder each with a `SKILL.md`.
- An icon for the directory listing, in the same folder as the manifest.
- `.mcp.json`: declares the remote MCP server (`type: http`, streamable HTTP at `https://mcp.omnicasa.com/mcp`).
- `.claude-plugin/marketplace.json`: makes this repo installable as a marketplace.

### Local development

```bash
# Validate the manifest, the marketplace and the directory checks
claude plugin validate .

# Run a session with the plugin loaded from disk
claude --plugin-dir .
```

### Releasing

Raise `version` in `.claude-plugin/plugin.json`, commit and push. Users of the marketplace pick it up with `/plugin marketplace update omnicasa`. Once the plugin is in the Claude directory, every new version on the tracked branch is checked again by Anthropic before it goes live.

## License

The files in this repository (the plugin manifest, MCP configuration and documentation) are MIT licensed, see [LICENSE](LICENSE). The Omnicasa MCP server and the Omnicasa service are not part of this repository and are not covered by this license. The Omnicasa name and logo are trademarks of Omnicasa and may not be used without permission.
