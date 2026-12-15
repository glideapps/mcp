# Glide MCP Server

Connect your AI tools to [Glide](https://www.glideapps.com)'s official MCP server and build, manage, and operate GlideOS apps, data, and workflows — from Claude, Cursor, VS Code, Codex, OpenCode, Gemini CLI, ChatGPT, or any MCP client.

- **Endpoint:** `https://mcp.glideapps.dev/mcp` (Streamable HTTP)
- **Authentication:** OAuth 2.1 — sign in with your Glide account when your client prompts you; no API keys to manage.
- **Documentation:** https://www.glideapps.com/docs/os/mcp

## What you can do

Version 2 of the server gives your AI tool a small set of broad tools, plus a `load` tool that hands it Glide's skills and instructions as it needs them. You can:

- **Projects** — create, list, search, rename, and delete GlideOS projects
- **Build apps** — scaffold an app, write its code, preview the build, and check runtime errors
- **Apps** — publish, promote, roll back, and manage app access, icon, color, address, and custom domains
- **Data** — query and change the project's database, manage backups, and import spreadsheets and CSVs into tables
- **Workflows** — run workflows and watch their runs; start them from a schedule, a webhook, a table change, an app event, or a connected service
- **Integrations** — find actions in outside services such as Slack, Gmail, and Google Sheets
- **Files & code** — read, write, search, and move project files; see their history and restore earlier versions; run backend code

Ask your AI tool things like:

> "List my Glide projects"
>
> "Create a new project called Inventory Tracker"
>
> "Show me the tables in my app's database"

## Setup

### Claude Code

```bash
claude mcp add --transport http glide https://mcp.glideapps.dev/mcp
```

### Claude (web and desktop)

Go to **Settings → Connectors → Add custom connector** and enter `https://mcp.glideapps.dev/mcp`.

### Cursor

Install the **Glide** plugin from the Cursor Marketplace: open **Settings → Plugins**, search for **Glide**, and click **Install**. Or run `/add-plugin glide` in chat.

The plugin lives in [`plugins/glide`](plugins/glide) and requires Cursor 3.13.0 or later.

To configure the MCP server manually instead:

[![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=glide&config=eyJ1cmwiOiJodHRwczovL21jcC5nbGlkZWFwcHMuZGV2L21jcCJ9)

Or add to `~/.cursor/mcp.json`:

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

### Grok Build

The [`plugins/glide`](plugins/glide) directory doubles as a Grok Build plugin: `.grok-plugin/plugin.json`, `.mcp.json`, and a `glideos-development` skill. Install it from Grok Build's plugin marketplace once the catalog entry is merged — see [Listing in the xAI plugin marketplace](#listing-in-the-xai-plugin-marketplace).

### VS Code

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=glide&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.glideapps.dev%2Fmcp%22%7D) [![Install in VS Code Insiders](https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=glide&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.glideapps.dev%2Fmcp%22%7D&quality=insiders)

Or from the command line:

```bash
code --add-mcp '{"name":"glide","type":"http","url":"https://mcp.glideapps.dev/mcp"}'
```

### Codex

```bash
codex mcp add glide --url https://mcp.glideapps.dev/mcp
codex mcp login glide
```

The login command opens your browser to sign in to Glide. Or add the server to `~/.codex/config.toml` yourself, then run `codex mcp login glide`:

```toml
[mcp_servers.glide]
url = "https://mcp.glideapps.dev/mcp"
```

### OpenCode

Add Glide under `mcp` in `opencode.json` (in your project, or globally at `~/.config/opencode/opencode.json`):

```json
{
  "mcp": {
    "glide": {
      "type": "remote",
      "url": "https://mcp.glideapps.dev/mcp",
      "enabled": true
    }
  }
}
```

OpenCode prompts you to sign in to Glide the first time the server connects. If it doesn't, run `opencode mcp auth glide`.

### Gemini CLI

This repository is also a Gemini CLI extension:

```bash
gemini extensions install https://github.com/glideapps/mcp
```

Then restart Gemini CLI.

### ChatGPT

Turn on **Developer mode** in ChatGPT, then add a connector with the URL `https://mcp.glideapps.dev/mcp` and choose **OAuth** as the authentication method.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=glide&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.glideapps.dev%2Fmcp%22%7D)

Or add to `~/.kiro/settings/mcp.json`:

```json
{
  "mcpServers": {
    "glide": {
      "url": "https://mcp.glideapps.dev/mcp"
    }
  }
}
```

## Repository layout

This repo packages the same MCP server for several agent ecosystems:

| Path | Format | Used by |
| --- | --- | --- |
| `.cursor-plugin/marketplace.json`, `plugins/glide/` | Cursor plugin | Cursor Marketplace |
| `plugin.json`, `mcp.json` | [Agent Plugin](https://agent-plugins.org) | Agent Plugin clients |
| `plugins/glide/.grok-plugin/plugin.json`, `plugins/glide/.mcp.json` | Grok Build plugin | Grok Build (xAI plugin marketplace) |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension | Gemini CLI |

Validate the Cursor plugin manifests with:

```bash
node scripts/validate-template.mjs
```

### Listing in the xAI plugin marketplace

Grok Build installs plugins from [`xai-org/plugin-marketplace`](https://github.com/xai-org/plugin-marketplace). Listing is one PR to that repo that adds a remote entry pointing at `plugins/glide` in this repo, pinned to an exact commit:

```json
{
  "name": "glide",
  "description": "Glide's official MCP server. Build, manage, and operate GlideOS apps: create and manage projects, query and modify app databases, run workflows, publish and roll back apps, and read, write, and search project files.",
  "category": "development",
  "source": {
    "source": "url",
    "url": "https://github.com/glideapps/mcp.git",
    "sha": "<40-character commit SHA>",
    "path": "plugins/glide"
  },
  "homepage": "https://www.glideapps.com/docs/os/mcp",
  "keywords": ["glide", "glideos", "glide apps", "glideapps"],
  "domains": ["glideapps.com"]
}
```

Get the commit to pin (a full 40-character lowercase SHA — branches, tags, and short SHAs are rejected):

```bash
git ls-remote https://github.com/glideapps/mcp.git HEAD
```

Then, in a fork of the marketplace repo, add the entry to `.grok-plugin/marketplace.json` and run what CI runs before opening the PR:

```bash
python3 scripts/generate-plugin-index.py
python3 scripts/validate-catalog.py
python3 scripts/generate-plugin-index.py --check
```

To ship a plugin update after this repo changes, bump the pinned `sha` in that entry and regenerate the index — don't open a second entry.

## Support

- Glide documentation: https://www.glideapps.com/docs
- Product questions and account help: https://www.glideapps.com/support
- Privacy policy: https://www.glideapps.com/legal/glide-os/privacy
- Bugs in the Cursor plugin, Grok Build plugin, Gemini CLI extension, or Agent Plugin manifests, or errors in this README: open an issue on this repository

## License

MIT
