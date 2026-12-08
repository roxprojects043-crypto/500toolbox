# 500Toolbox MCP Server

500Toolbox is a hosted MCP server that gives AI assistants 30 file, image and network tools, including PDF conversion, background removal, OCR, and DNS and SEO checks. It runs over streamable HTTP, so there is nothing to install for clients that support remote MCP servers.

- Endpoint: https://api.500toolbox.com/api/mcp
- Docs: https://www.500toolbox.com/api/mcp
- Website: https://www.500toolbox.com
- MCP Registry: `io.github.roxprojects043-crypto/500toolbox`
- npm bridge for stdio-only clients: `@500toolbox/mcp`

## Pricing

Free tier: 100 credits per month plus 200 welcome credits. After that, pay per successful call. No subscription.

## Authentication

Create a free account at https://www.500toolbox.com and copy your API key from the dashboard. Send it as the `x-api-key` header or as `Authorization: Bearer <key>`.

## Remote setup (streamable HTTP)

Claude Code:

```bash
claude mcp add --transport http 500toolbox https://api.500toolbox.com/api/mcp --header "x-api-key: YOUR_API_KEY"
```

Cursor, VS Code or Windsurf (`mcp.json`):

```json
{
  "mcpServers": {
    "500toolbox": {
      "url": "https://api.500toolbox.com/api/mcp",
      "headers": { "x-api-key": "YOUR_API_KEY" }
    }
  }
}
```

## Stdio setup (npm bridge)

For clients that only support local stdio servers:

```json
{
  "mcpServers": {
    "500toolbox": {
      "command": "npx",
      "args": ["-y", "@500toolbox/mcp"],
      "env": { "TOOLBOX_API_KEY": "YOUR_API_KEY" }
    }
  }
}
```

## Tools

30 tools across file conversion, PDF tools, image tools, OCR, and network and SEO checks. Examples: PDF to Word conversion, image background removal, DNS lookup, SSL and SEO checks. The full current tool list is returned by the server itself through `tools/list` and documented at https://www.500toolbox.com/api/mcp.

## Support

Email: roxprojects043@gmail.com

## Licence

MIT. The hosted 500Toolbox service is operated by rox projects (Hami Tech). This repository contains documentation and client configuration for the hosted MCP server.
