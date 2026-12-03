---
name: glideos-development
description: Conventions for building and operating GlideOS apps, data, and workflows through the Glide MCP server. Use when working with the `glide` MCP server tools — creating or editing projects, querying app databases, running workflows, or publishing apps.
---

# Working with Glide

These conventions apply when using the `glide` MCP server tools.

## Load skills first

The server hands out its guidance through the `load` tool. Name everything you need in one call.

- Before building or changing a GlideOS app, load the `freeform` skill. It is the brief for how GlideOS apps are structured and must be followed.
- Load other skills before the work they cover: `data` before a table or query, `auth` for sign-in or per-user data, `ai` for model calls, `workflows` for scheduled or background jobs, `integrations` for an outside service, and `components` for form-control props.
- Tools that take an `action` (`app`, `database`, `spreadsheet`, `integration`, `workflow`, `trigger`, `history`, `auth`, and the read-only `*_read` versions) describe their actions through `load`. Load a tool before first calling it.
- After changing app code, call `preview` and fix everything it reports, then check `runtime_errors`.

## Projects

Most tools operate on a project. If the user has not identified a project, list or search their projects first and confirm which one to work in before making changes.

## Authentication

Signing in happens through Glide's OAuth flow the first time a tool is used. There are no API keys to manage. The connected user's organization determines which projects and data are accessible.

## Destructive operations

Deleting apps or projects, dropping tables or deleting rows, restoring backups, and rolling back releases affect live user data. Confirm the target and the intent with the user before running them.
