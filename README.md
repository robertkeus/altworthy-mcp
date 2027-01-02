<img src="https://raw.githubusercontent.com/robertkeus/altworthy-mcp/main/icon-512.png" width="56" alt="Altworthy">

# Altworthy MCP server

Find alternatives to Big Tech apps and check who owns them. Altworthy gives your assistant a source and a date for each fact it can verify. You can compare up to four products and see what is still unknown.

[Try the directory](https://altworthy.com) · [Screenshots](https://github.com/robertkeus/altworthy-mcp/tree/main/screenshots) · [Tool reference](https://altworthy.com/agents) · [Claude directory](https://claude.ai/directory/altworthy) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.altworthy%2Fdirectory/versions/latest)

## Connect

Use **https://altworthy.com/mcp** with Streamable HTTP. Altworthy hosts the server. Lookups are free and need no account or API key. The daily allowance is 1,000 products per person or address.

This repository contains the official connection guide, client settings and registry manifest. The service runs on Altworthy’s infrastructure. There is no local server to build.

### Claude Code

```sh
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

### Codex

```sh
codex mcp add altworthy --url https://altworthy.com/mcp
```

If you prefer editing the configuration, merge [this TOML section](https://github.com/robertkeus/altworthy-mcp/blob/main/examples/codex.toml) into your Codex config.

### Gemini CLI

```sh
gemini extensions install https://github.com/robertkeus/altworthy-mcp
```

The [extension manifest](https://github.com/robertkeus/altworthy-mcp/blob/main/gemini-extension.json) connects directly to the hosted service.

### Kiro

[Add Altworthy to Kiro](https://kiro.dev/launch/mcp/add?name=altworthy&config=%7B%22url%22%3A%22https%3A%2F%2Faltworthy.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D). Review the server address before you confirm. The link leaves automatic tool approval off.

Try asking, “Which alternatives to Google Analytics can I host myself? Compare Matomo and OpenPanel and show me the sources.”

[Privacy policy](https://altworthy.com/privacy) · [Get help](mailto:hello@altworthy.com)

### VS Code and other MCP clients

For VS Code, merge [the server entry](https://github.com/robertkeus/altworthy-mcp/blob/main/examples/vscode-mcp.json) into the `servers` object in `.vscode/mcp.json`. Clients that use `mcpServers` and an HTTP transport can use [this example](https://github.com/robertkeus/altworthy-mcp/blob/main/examples/mcp.json). Preserve any existing servers. If your client asks for a URL, paste the endpoint above.

## Try it

- “Find three Gmail alternatives with a free plan from companies based in Europe. Link to the evidence.”
- “Compare Proton Mail and Tuta on ownership, price and licensing. Tell me which facts are unknown.”
- “Who owns Signal? Show me the source and when you checked it.”

A company’s location tells you where the company is based. Check its hosting terms separately for data residency.

## Tools and permissions

| Task | Tools |
| --- | --- |
| Find alternatives and filter results | `find_alternatives`, `search_products`, `list_options` |
| Verify ownership and compare products | `get_owner`, `get_product`, `compare_products` |
| Browse products, companies and facts due for review | `list_products`, `list_companies`, `get_company`, `list_work` |
| Submit a product, check a submission or suggest a correction | `submit_product`, `get_submission`, `propose_change` |

Only the last row requires OAuth. Connect to `https://altworthy.com/mcp/add` if your client needs to request sign-in at connection time for these actions. Review submissions before authorizing them.

## Browser clients

The [MCP endpoint](https://altworthy.com/mcp) supports CORS. Browser clients can send JSON-RPC requests with `POST` from any origin. The endpoint answers `OPTIONS` preflight requests and returns `Access-Control-Allow-Origin: *`.

Omit cookies. The ten public lookup tools need no credentials. For the three signed-in tools, use OAuth and send the access token in the `Authorization` header.

## Test a connection

List the tools, then call `get_owner` with `{"product":"signal"}`. The response includes the company and dated sources. To test alternatives, call `find_alternatives` with `{"app":"gmail","limit":3}`.

[Plain-text reference](https://altworthy.com/agents.md) · [Registry manifest](https://github.com/robertkeus/altworthy-mcp/blob/main/server.json) · [hello@altworthy.com](mailto:hello@altworthy.com)
