# Rectify MCP server

Run your SaaS from chat. Rectify's hosted MCP server lets AI assistants work with your Rectify project: support inbox, feedback and bug reports, roadmap, changelog, help center, surveys and uptime monitoring.

This repository holds the documentation for the server. The server itself is hosted by Rectify, so there is nothing to install or run.

## Server URL

```
https://api.rectify.so/v1/mcp
```

Transport: Streamable HTTP. Sign-in: OAuth. The first time you connect, your client opens a Rectify sign-in page. You need a Rectify account (https://www.rectify.so).

## Set it up

**VS Code / GitHub Copilot**: add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "rectify": { "type": "http", "url": "https://api.rectify.so/v1/mcp" }
  }
}
```

**Cursor**: add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rectify": { "url": "https://api.rectify.so/v1/mcp" }
  }
}
```

**Claude Code**:

```
claude mcp add --transport http rectify https://api.rectify.so/v1/mcp
```

**Claude and ChatGPT**: add a custom connector with the server URL above.

## What you can ask

- "What's in my support inbox today? Draft replies to the urgent ones."
- "Show the top-voted feature requests and add the top three to the roadmap."
- "Write a changelog entry for the features we shipped this week."
- "Which help articles are missing, based on recent support questions?"
- "Are any of my monitors down? Open an incident if the API is failing."

## Tools

About 145 tools in these areas: inbox, feedback, roadmap, changelog, help center, documents, surveys, contacts and companies, campaigns, workflows, widget, uptime monitors, incidents and status page, code scans, analytics and session replays.

Read tools run straight away. Anything that sends, publishes or deletes asks you first. Access is limited to the Rectify projects of the signed-in user, and can be revoked at any time from Rectify settings.

## Support

- Website: https://www.rectify.so
- Email: support@rectify.so
