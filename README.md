# Autovella MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-yashaswigarg-tech-autovella-mcp-registry-71c93ed3/badge.svg)](https://www.tensorblock.co/mcp/servers/github-yashaswigarg-tech-autovella-mcp-registry-71c93ed3)

Autovella is a PSA platform for agencies and other service businesses. It keeps CRM, projects, timesheets, expenses and invoicing in one place. This MCP server lets an AI assistant work with that data as you, with your own role and permissions.

- **Server URL:** `https://mcp.autovella.cloud/mcp` (Streamable HTTP, hosted by Autovella)
- **Sign-in:** OAuth for web assistants, or a personal access token for coding tools
- **Access:** you choose read-only or read and write
- **Registry name:** `io.github.yashaswigarg-tech/autovella`
- **Setup guide:** https://autovella.com/knowledge-base/connecting-claude-chatgpt-grok-and-gemini-to-autovella

This repository holds the public listing and setup files. The server itself is hosted and its source code is not published here.

## What you can ask for

- List open projects, or the tasks in one project
- Look up accounts, contacts and deals
- Check timesheets and time off
- Create a task, log time or draft an invoice (needs read and write access)

You need an Autovella account. You can sign up at https://autovella.cloud/signup.

## Connect

### Claude or ChatGPT on the web

1. Open the connector settings and add a custom connector.
2. Paste `https://mcp.autovella.cloud/mcp`.
3. Sign in to Autovella and pick read-only or read and write.

### Claude Code and other coding tools

In Autovella, open Profile, find the MCP card and create a token. It starts with `pat_` and is shown once.

```bash
claude mcp add --transport http autovella https://mcp.autovella.cloud/mcp --header "Authorization: Bearer pat_your_token"
```

For tools that use a JSON config:

```json
{
  "mcpServers": {
    "autovella": {
      "type": "http",
      "url": "https://mcp.autovella.cloud/mcp",
      "headers": { "Authorization": "Bearer pat_your_token" }
    }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/yashaswigarg-tech/autovella-mcp-registry
```

It asks for your Autovella token during install.

## Staying safe

Start with read-only. The server includes some delete actions, so a read and write connection can remove records. Use a separate token for each assistant, and revoke any you stop using from your Profile.

## Support

sales@autovella.com or https://autovella.com/contact

## For maintainers

Run the "Publish to MCP Registry" workflow after changing `server.json`, and raise `version` each time.
