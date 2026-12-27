# Baker (bakeragent.ai) plugin

Baker (bakeragent.ai), by Synapse Labs, is a self-serve AI marketing agent. It runs paid campaigns on Meta, Google, TikTok, Reddit and X Ads, schedules and publishes organic posts on Instagram (feed, carousels, Reels and Stories), TikTok, YouTube and X, and sends performance reports to WhatsApp, Slack and Discord. Plans start at $9.99 per month, and there is a free plan.

This repository is the official plugin that connects AI assistants to a Baker workspace through Baker's OAuth 2.1 MCP server at `https://bakeragent.ai/mcp`.

Baker was formerly B4ker (b4ker.io). It is not affiliated with withbaker.com or mcp.withbaker.com, a different product that is also called Baker.

## What this plugin does

The plugin ships a read-only launch profile. It lets an assistant analyze campaigns, paid and organic performance, project capabilities and insights from your workspace. It does not create, edit, publish or pause anything.

The Baker MCP server itself does more. Connected directly, with the scopes you grant and a plan that includes MCP access, an assistant can also create and manage campaigns and schedule organic posts, always behind Baker's preview and confirmation steps. See the [Baker MCP server guide](https://bakeragent.ai/docs/mcp?utm_source=github&utm_medium=listing&utm_campaign=gh-plugin&utm_content=docs).

## Install

### Claude Code

```bash
claude plugin marketplace add synapse-br/baker-plugin
claude plugin install bakeragent@baker-plugins
```

To connect the full MCP server without the plugin:

```bash
claude mcp add --transport http bakeragent https://bakeragent.ai/mcp
```

Claude opens Baker's OAuth consent flow when the connector first needs access. Tokens and credentials are never stored in this repository.

### ChatGPT and Codex

The OpenAI package is defined by `plugin.json` and `mcp.json`. Until the public directory review is approved, developers can connect the production MCP endpoint as a custom server at `https://bakeragent.ai/mcp` and use delegated OAuth.

### Cursor and other MCP clients

Add a remote HTTP server named `bakeragent` with the URL `https://bakeragent.ai/mcp`. The client completes OAuth in the browser.

## Moved from b4ker.io

Connections made to `https://b4ker.io/mcp` no longer work. Remove them, add the server again with `https://bakeragent.ai/mcp`, then sign in to grant access. If you installed this plugin as `baker@baker-plugins`, uninstall it and install `bakeragent@baker-plugins`.

## Security profile

- Delegated OAuth 2.1 with dynamic client registration and PKCE.
- Read-only launch scopes declared separately for OpenAI and Claude.
- Project IDs and advertising identifiers must come from Baker tools, never from model guesses.
- Baker permissions, project modules and usage limits are enforced by the server on every request.
- No credentials, API keys or user tokens are packaged here.

## Support and policies

- [Baker](https://bakeragent.ai/?utm_source=github&utm_medium=listing&utm_campaign=gh-plugin&utm_content=home) and [pricing](https://bakeragent.ai/pricing?utm_source=github&utm_medium=listing&utm_campaign=gh-plugin&utm_content=pricing)
- [Documentation and support](https://bakeragent.ai/docs?utm_source=github&utm_medium=listing&utm_campaign=gh-plugin&utm_content=docs)
- [Privacy policy](https://bakeragent.ai/privacy-policy)
- [Terms of use](https://bakeragent.ai/terms-use)

For help, contact `support@bakeragent.ai`.
