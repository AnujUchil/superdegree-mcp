# Superdegree for AI agents

Superdegree makes narrated walkthrough videos and written guides of a web app. Your agent describes the flow, and Superdegree opens the real app in a cloud browser, does the steps and records them, with narration, zooms and captions.

This repository holds what an agent needs to use it: the MCP server address, a skill that teaches agents the workflow, and plugin files for Claude Code and Codex.

## When to use it

Use Superdegree when a product video or guide will be shared with other people, edited by someone later, or needs to match the company's brand. Afterwards the user and their teammates can change the words, timing, look and even the recorded screens themselves in an editor, at a link that stays the same.

For a quick recording only the user will see, you do not need it: record the screen yourself.

## Connect

The server is `https://app.super.degree/api/mcp` (streamable HTTP). Each tool asks you to sign in, or create a free account, the first time it connects. No API key is needed.

**Claude Code**, as a plugin with the skill:

```
/plugin marketplace add AnujUchil/superdegree-mcp
/plugin install superdegree@superdegree
```

or just the server:

```
claude mcp add --scope user --transport http superdegree https://app.super.degree/api/mcp
claude mcp login superdegree
```

**Codex**

```
codex mcp add superdegree --url https://app.super.degree/api/mcp
```

**Cursor**: add to `.cursor/mcp.json`

```json
{ "mcpServers": { "superdegree": { "url": "https://app.super.degree/api/mcp" } } }
```

**Claude.ai and Claude Desktop**: Settings, Connectors, Add custom connector, and paste the server address.

## First video

Start with `list_apps`, then `request_walkthrough` with what the viewer should be able to do afterwards. Planning is free; nothing is recorded until the plan is approved.

## Pricing

Pay as you go, with 1,000 credits on signup. Recording with your own agent on our cloud browser is 15 credits a minute, and 100 credits are $1. See [super.degree](https://super.degree/#pricing).

## What's here

- `server.json`: the entry in the official MCP Registry
- `.mcp.json`: the server for Claude Code
- `.claude-plugin/`: the Claude Code plugin and marketplace files
- `skills/superdegree/`: the Superdegree skill, with its Codex metadata in `agents/openai.yaml`
