# Baker plugin

The official Baker plugin connects AI assistants to the advertising intelligence already available in your Baker workspace.

It combines a portable Agent Plugins package, a Claude plugin manifest, and Baker's production OAuth 2.1 MCP server at `https://b4ker.io/mcp`. The initial public profile is read-only: it can analyze campaigns, paid and organic performance, project capabilities, and insights, but it cannot mutate advertising accounts or subscriptions.

## Install from this repository

### Claude Code

```bash
claude plugin marketplace add synapse-br/baker-plugin
claude plugin install baker@baker-plugins
```

Claude opens Baker's OAuth consent flow when the connector first needs access. Tokens and credentials are never stored in this repository.

### ChatGPT and Codex

The OpenAI package is defined by `plugin.json` and `mcp.json`. Until the public-directory review is approved, developers can connect the production MCP endpoint as a custom server at `https://b4ker.io/mcp` and use delegated OAuth.

## Security profile

- Delegated OAuth 2.1 with dynamic client registration and PKCE.
- Read-only launch scopes declared separately for OpenAI and Claude.
- Project IDs and advertising identifiers must come from Baker tools, never from model guesses.
- Baker permissions, project modules, and usage limits are enforced by the server on every request.
- No credentials, API keys, or user tokens are packaged here.

## Support and policies

- [Documentation and support](https://b4ker.io/docs)
- [Privacy policy](https://b4ker.io/privacy-policy)
- [Terms of use](https://b4ker.io/terms-use)

For help, contact `support@b4ker.io`.
