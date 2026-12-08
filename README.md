# 500Toolbox MCP Server

500Toolbox is a hosted MCP server that gives AI assistants 30 file, image and network tools, including PDF conversion, background removal, and DNS and SEO checks. It runs over streamable HTTP, so there is nothing to install for clients that support remote MCP servers.

- Endpoint: https://api.500toolbox.com/api/v1/mcp
- Docs: https://www.500toolbox.com/api/mcp
- Website: https://www.500toolbox.com/
- MCP Registry: `io.github.roxprojects043-crypto/500toolbox`
- npm bridge for stdio-only clients: `@500toolbox/mcp`
- Installation instructions for AI assistants: [llms-install.md](llms-install.md)

## Pricing

Free tier: 100 credits per month plus 200 welcome credits. After that, pay per successful call. No subscription.

## Authentication

Create a free account at https://www.500toolbox.com/ and create an API key at https://www.500toolbox.com/api/dashboard/keys. Send the key in the `Authorization` header as `Bearer <key>`, for example `Authorization: Bearer tb_live_your_key`. Connecting without a key lets a client list the tools and read their schemas. A key is needed to run a tool.

## Remote setup (streamable HTTP)

Claude Code:

```bash
claude mcp add --transport http toolbox https://api.500toolbox.com/api/v1/mcp --header "Authorization: Bearer tb_live_your_key"
```

Cline (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "toolbox": {
      "type": "streamableHttp",
      "url": "https://api.500toolbox.com/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer tb_live_your_key"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Cursor and other clients that use `url` with headers (`mcp.json`):

```json
{
  "mcpServers": {
    "toolbox": {
      "url": "https://api.500toolbox.com/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer tb_live_your_key"
      }
    }
  }
}
```

Clients that use `serverUrl` (for example Windsurf and n8n):

```json
{
  "mcpServers": {
    "toolbox": {
      "serverUrl": "https://api.500toolbox.com/api/v1/mcp/connect",
      "headers": { "Authorization": "Bearer tb_live_your_key" }
    }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "toolbox": {
      "type": "http",
      "url": "https://api.500toolbox.com/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer tb_live_your_key"
      }
    }
  }
}
```

Apps with remote MCP sign-in (OAuth), such as Claude and ChatGPT, can connect with this server URL and sign in instead of using a key: https://api.500toolbox.com/api/v1/mcp/connect

## Stdio setup (npm bridge)

For clients that only support local stdio servers (Node.js 18 or newer):

```json
{
  "mcpServers": {
    "toolbox": {
      "command": "npx",
      "args": ["-y", "@500toolbox/mcp"],
      "env": { "TOOLBOX_API_KEY": "tb_live_your_key" }
    }
  }
}
```

## Tools

30 tools across file conversion, PDF tools, image tools, and network and SEO checks. Examples: PDF to Word conversion, image background removal, DNS lookup, SSL and SEO checks. The full current tool list is returned by the server itself through `tools/list` and documented at https://www.500toolbox.com/api/mcp.

## Support

Email: roxprojects043@gmail.com

## Licence

MIT. The hosted 500Toolbox service is operated by rox projects (Hami Tech). This repository contains documentation and client configuration for the hosted MCP server.
