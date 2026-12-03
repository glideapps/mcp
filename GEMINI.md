# Glide

This extension connects Gemini CLI to Glide's official MCP server, which exposes tools for building and operating GlideOS applications: creating and managing projects, working with app data and databases, running workflows, publishing apps, and more.

Guidance for working with these tools:

- The server hands out its guidance through the `load` tool. Before building or changing a GlideOS app, load the `freeform` skill: it is the brief for how GlideOS apps are structured and must be followed. Load other skills (`data`, `auth`, `ai`, `workflows`, `integrations`, `components`) before the work they cover, naming everything you need in one call.
- Tools that take an `action` (`app`, `database`, `spreadsheet`, `integration`, `workflow`, `trigger`, `history`, `auth`, and the read-only `*_read` versions) describe their actions through `load`. Load a tool before first calling it.
- After changing app code, call `preview` and fix everything it reports, then check `runtime_errors`.
- Most tools operate on a project. If the user has not identified a project, list or search their projects first and confirm which one to work in.
- Deleting apps or projects, dropping tables or deleting rows, restoring backups, and rolling back releases affect live user data. Confirm the target and the intent with the user first.
- Signing in happens through Glide's OAuth flow the first time a tool is used. The connected user's organization determines which projects and data are accessible.
