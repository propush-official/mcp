# Propush MCP Connector

The Propush MCP Connector lets you work with your Propush publisher account through a third-party AI assistant application of your choice (e.g. Claude, ChatGPT, Cursor).

The Connector is a hosted (remote) MCP server:

```
https://mcp.propush.me
```

There is nothing to download or install: add this URL to your AI client and sign in with your Propush account.

## What it does

Once connected, your AI assistant can, upon your instructions:

- list your sites and ad zones, check their status, and create new OnClick zones
- retrieve statistics and earnings for any date range, grouped by site, zone, country, or day
- check your balance and account details
- show trending GEOs for the Landing Constructor and browse your constructors
- set or remove postback URLs on your zones, one at a time or in bulk
- search the Propush help documentation

Most tools only read data. The write operations (creating zones and landing constructors, managing postbacks) take immediate effect on your live account, so review what your AI assistant is about to do before you approve it.

## Requirements

- A Propush publisher account;
- An MCP-compatible AI client that supports remote MCP servers with OAuth (e.g. Claude, ChatGPT, Claude Code, Cursor).

## Setup

1. Add `https://mcp.propush.me` to your AI client as a remote MCP server (see the examples below).
2. When the client opens the Propush sign-in page, log in to your Propush account and approve the access request.

No API token has to be created or stored in a configuration file: the client obtains access through OAuth after you sign in. Without your approval, the Connector has no access to any account.

### Claude (claude.ai and Claude Desktop)

1. Open **Settings → Connectors**.
2. Find **Propush.me** in the connector directory and click **Connect**. If it is not listed for you, click **Add custom connector** and enter the URL `https://mcp.propush.me`.
3. Sign in to your Propush account.

Step-by-step guide: <https://mcp.propush.me/help/claude>

### ChatGPT

1. Open **Settings → Apps → Advanced settings** and enable **Developer mode**.
2. Add a new MCP server and paste `https://mcp.propush.me`.
3. Sign in to your Propush account.

Custom MCP servers in Developer mode require a paid ChatGPT plan and are available on the web only.

Step-by-step guide: <https://mcp.propush.me/help/chatgpt>

### Claude Code

```sh
claude mcp add --transport http propush https://mcp.propush.me
```

Then run `/mcp` inside Claude Code and authenticate the `propush` server.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "propush": {
      "url": "https://mcp.propush.me"
    }
  }
}
```

Then open **Settings → MCP** and log in to the `propush` server.

### Other clients

Any client that supports the Streamable HTTP transport with OAuth 2.0 authorization works the same way: point it at `https://mcp.propush.me` and complete the sign-in when prompted.
