<p align="center">
  <a href="https://codz.com/mcp">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/codz-com/codz-mcp/main/.github/assets/readme-dark.webp">
      <img src="https://raw.githubusercontent.com/codz-com/codz-mcp/main/.github/assets/readme-light.webp" width="880" alt="A round plug lying in a coil of its own lead. Its two metal contacts are the Codz mark. Round the rim it reads https://codz.com/api/mcp, Streamable HTTP, OAuth 2.1.">
    </picture>
  </a>
</p>

# Codz MCP Servers

Official Model Context Protocol (MCP) registry manifests, agent plugin config, and setup guide for [Codz](https://codz.com).

## Available MCP Servers

| Server | Transport | Auth | URL |
| --- | --- | --- | --- |
| **Codz (`com.codz/mcp`)** | Streamable HTTP | OAuth 2.1 (PKCE S256) or `codz_sk_` API key | `https://codz.com/api/mcp` |
| **Codz Docs (`com.codz/docs-mcp`)** | Streamable HTTP | None (public read-only) | `https://codz.com/api/docs-mcp` |
| **Local Mac (`codz mcp`)** | stdio | Local Mac app | `~/.local/bin/codz mcp` |

## Quickstart

### Claude Code
```bash
claude mcp add --transport http codz https://codz.com/api/mcp
claude mcp add --transport http codz-docs https://codz.com/api/docs-mcp
```

### Codex
```bash
codex mcp add codz --url https://codz.com/api/mcp
```

### Cursor / MCP JSON
```json
{
  "mcpServers": {
    "codz": { "url": "https://codz.com/api/mcp" },
    "codz-docs": { "url": "https://codz.com/api/docs-mcp" }
  }
}
```

## Documentation & Discovery

- [Developer Portal](https://codz.com/developers)
- [MCP Overview](https://codz.com/mcp)
- [API & MCP Docs](https://codz.com/docs/account/api)
- [OpenAPI 3.1 Spec](https://codz.com/openapi.json)
- [Zero-Auth API Sandbox](https://codz.com/api/v1/sandbox)
- [Official TypeScript SDK](https://github.com/codz-com/codz-sdk)
