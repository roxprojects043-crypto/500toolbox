# 500Toolbox MCP Server: installation instructions

These instructions are written for an AI assistant setting up the 500Toolbox MCP server for a user. Follow the steps in order. Ask the user for their API key if you do not have it. Never invent a key.

## What this server is

500Toolbox is a hosted MCP server with 30 file, image and network tools, including PDF conversion, background removal, DNS and SEO checks, hashing, QR codes and website screenshots. The tools run on 500Toolbox servers. For the remote option there is nothing to install locally.

- Remote endpoint (streamable HTTP): https://api.500toolbox.com/api/v1/mcp
- Documentation: https://www.500toolbox.com/api/mcp
- Website: https://www.500toolbox.com/
- npm stdio bridge: @500toolbox/mcp
- Pricing: free tier with 100 credits per month plus 200 welcome credits. After that, pay per successful call. No subscription. Failed calls are not charged.

## Step 1: Get a free API key

1. Tell the user to create a free account at https://www.500toolbox.com/ if they do not have one.
2. Tell the user to open https://www.500toolbox.com/api/dashboard/keys and create an API key.
3. Ask the user to paste the key to you. In every config below, replace the placeholder tb_live_your_key with the real key.
4. Treat the key as a secret. Do not commit it to a public repository and do not print it back in full.

Note: connecting without a key lets a client list the tools and read their schemas. A key is needed to run a tool.

## Step 2: Add the remote server (recommended)

Use the block that matches the user's MCP client.

### Cline

Open the Cline MCP settings file (cline_mcp_settings.json) from the Cline MCP Servers panel, then add this entry inside "mcpServers". Cline needs "type": "streamableHttp" for remote servers. Without it, Cline assumes the legacy SSE transport and the connection fails.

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

### Cursor and other clients that use "url" with headers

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

### Clients that use "serverUrl" (for example Windsurf and n8n)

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

### VS Code (Copilot)

Create .vscode/mcp.json in the workspace, paste this block with the real key, then click Start above the entry.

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

### Claude Code

Run this command in a terminal, with the real key in place of the placeholder:

```bash
claude mcp add --transport http toolbox https://api.500toolbox.com/api/v1/mcp --header "Authorization: Bearer tb_live_your_key"
```

### Apps with remote MCP sign-in (OAuth)

Claude and ChatGPT can connect with sign-in instead of a key. Add a custom connector with this server URL and sign in when asked:

https://api.500toolbox.com/api/v1/mcp/connect

## Step 3: Alternative for stdio only clients (npm bridge)

If the client only speaks stdio, use the npm bridge @500toolbox/mcp. It needs Node.js 18 or newer. Add this entry to the client's MCP config:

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

The environment variable name is TOOLBOX_API_KEY. The bridge forwards calls to https://api.500toolbox.com/api/v1/mcp.

## Step 4: Verify the connection

1. Restart or reconnect the MCP client so it reloads its server list.
2. Confirm that a server named toolbox connects and lists 30 tools, for example dns-lookup, ssl-check, remove-background and word-to-pdf.
3. Run one cheap test call, for example dns-lookup for example.com (1 credit). A successful result with real DNS records means the setup is complete.
4. If the tool list loads but calls fail with an authentication error, the key is missing or wrong. Recheck Step 1 and make sure the header reads exactly Authorization: Bearer followed by the key, with no extra spaces or quotes.
5. If the connection fails in Cline, check that "type" is "streamableHttp" and that the URL ends with /api/v1/mcp, not /api/mcp.

## Notes for the assistant

- Every tool shows its credit cost in its description. Prefer the cheapest tool that does the job, and tell the user the cost before running an expensive tool.
- Credits are charged only on success. Invalid requests are free.
- File tools accept an uploaded file, a URL, or base64 content, depending on the tool schema. Read the schema before calling.
- Full tool reference: https://www.500toolbox.com/api/mcp
