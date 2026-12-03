# Glide

Plugin that connects agents to [Glide](https://www.glideapps.com)'s official [Model Context Protocol](https://modelcontextprotocol.io/) server. Packaged for both Cursor (`.cursor-plugin/plugin.json`, `mcp.json`, `rules/`) and Grok Build (`.grok-plugin/plugin.json`, `.mcp.json`, `skills/`).

Build and operate GlideOS applications: create and manage projects, query and modify app databases, run workflows, publish apps, and more.

## Install

### Cursor

1. Open **Cursor Settings → Plugins**.
2. Search for **Glide**.
3. Click **Install**, then complete the Glide sign-in prompt.

Or run `/add-plugin glide` in chat.

### Grok Build

Install **Glide** from Grok Build's plugin marketplace ([`xai-org/plugin-marketplace`](https://github.com/xai-org/plugin-marketplace)), then complete the Glide sign-in prompt.

## MCP

```json
{
  "mcpServers": {
    "glide": {
      "type": "http",
      "url": "https://mcp.glideapps.dev/mcp"
    }
  }
}
```

Auth is OAuth 2.1 against Glide. The client prompts for Glide sign-in when the plugin connects — there are no API keys to manage. Access requires a [Glide plan](https://www.glideapps.com/pricing) that includes the MCP server feature.

## What you can do

- **Projects** — create, list, search, rename, and delete GlideOS projects
- **Build apps** — scaffold an app, write its code, preview the build, and check runtime errors
- **Apps** — publish, promote, roll back, and manage app access, icon, color, address, and custom domains
- **Data** — query and change the project's database, manage backups, and import spreadsheets and CSVs into tables
- **Workflows** — run workflows and watch their runs; start them from a schedule, a webhook, a table change, an app event, or a connected service
- **Integrations** — find actions in outside services such as Slack, Gmail, and Google Sheets
- **Files & code** — read, write, search, and move project files; see their history and restore earlier versions; run backend code

Ask your agent things like:

> "List my Glide projects"
>
> "Show me the tables in my app's database"

## Rules and skills

- `rules/glideos-development.mdc` (Cursor) and `skills/glideos-development/SKILL.md` (Grok Build) — same guidance in each client's format: tells the agent to load Glide's skills with the `load` tool before it builds, how to pick a project, and to confirm before destructive operations.

## Docs

- Glide MCP setup: https://www.glideapps.com/docs/os/mcp
- Glide documentation: https://www.glideapps.com/docs

## Logo

Glide's official symbol (`assets/logo.svg`): the white mark on the round black badge.

## License

MIT
