# Agents and MCP Servers

We run two complementary MCP servers via Docker Compose:

- **HashiCorp terraform-mcp-server**: best source for up-to-date provider/module docs while generating new Terraform.
- **Serena MCP + Terraform language server**: best for symbol-aware edits, refactors, and multi-file changes inside an existing repo. Workspace is mounted from the host so Serena can edit files.

## Terraform MCP server (docker compose)

- Transport: `streamable-http`
- Host binding: `127.0.0.1` by default for safety
- Endpoint: `${MCP_ENDPOINT:-/mcp}` on port `${MCP_PORT:-8080}`
- Start: `cp .env.example .env && docker compose up -d`

### Connecting from Cursor (HTTP MCP)

- Point Cursor to `http://127.0.0.1:${MCP_PORT:-8080}${MCP_ENDPOINT:-/mcp}`.
- Keep the Docker host binding on `127.0.0.1` unless you explicitly need remote access.
- If your Cursor version needs a specific JSON shape for HTTP MCP servers, use the versioned schema docs or ask the team for the pinned snippet.
- Container healthcheck is disabled (distroless image lacks shell/curl); use host-side `curl http://127.0.0.1:${MCP_PORT:-8080}/health` instead.

## Serena MCP (for Terraform code edits)

- Service name: `serena-mcp` (Docker Compose).
- Transport: SSE on port `${SERENA_MCP_PORT:-9121}` (bound to `127.0.0.1`).
- Workspace: current repo is mounted into `/workspaces/project`.
- Command: runs `serena-mcp-server` with `--transport sse` and context `claude-code` (image-bundled venv).

### Connecting from Cursor (SSE MCP)

- Start services: `docker compose up -d`.
- Run `docker logs -f serena-mcp` and copy the SSE URL/path Serena prints (commonly `http://127.0.0.1:${SERENA_MCP_PORT:-9121}/sse`).
- Add that URL to Cursor’s HTTP/SSE MCP server config.

### Notes

- Serena expects `terraform-ls` to be available in the image; the official image ships with Terraform LSP support. If you swap images, ensure `terraform-ls` remains available.
- Keep bindings on `127.0.0.1` unless you explicitly need remote access.
