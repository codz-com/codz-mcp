# Codz — Instructions for AI Agents

Codz (`https://codz.com`) is a native Mac workspace for running Claude Code, ChatGPT (Codex), Grok Build, OpenCode, OpenRouter, DeepSeek, and Ollama side by side.

## Entry Points

- **Site index:** `https://codz.com/llms.txt`
- **Public Docs MCP (zero auth, Streamable HTTP):** `https://codz.com/api/docs-mcp`
  - Tools: `search_codz_docs`, `get_codz_doc`, `get_codz_plans_and_changelog`
- **Hosted Product MCP (OAuth 2.1 PKCE or `codz_sk_` Bearer key):** `https://codz.com/api/mcp`
  - Tools: `get_usage`, `list_trackers`, `list_issues`, `get_issue`, `create_issue`, `update_issue`, `comment_on_issue`, `link_issues`, `add_issue_link`, `list_cloud_machines`, `delete_cloud_machine`, webhooks
- **REST API OpenAPI 3.1 spec:** `https://codz.com/openapi.json`
- **Zero-auth API Sandbox:** `https://codz.com/api/v1/sandbox`
- **Auth walkthrough:** `https://codz.com/auth.md`
- **Local Mac CLI & MCP:** `codz` and `codz mcp` (`https://codz.com/cli`, `https://codz.com/docs/cli/mcp`)

## Best Practices

1. Start with `https://codz.com/api/docs-mcp` or `https://codz.com/llms.txt` for product, pricing, and API documentation.
2. Test write payloads against the stateless sandbox (`https://codz.com/api/v1/sandbox/issues`) before calling production endpoints.
3. Always pass an `Idempotency-Key` header (REST) or `_meta["codz.com/idempotency-key"]` (MCP) when retrying write operations.
4. For `Accept: text/markdown`, Codz serves Markdown mirrors on `/`, `/pricing`, `/docs`, `/rankings`, `/changelog`, `/developers`, `/mcp`, and `/cli`.
