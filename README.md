# Terraform + Serena MCP (local, dockerized)

Local-friendly Docker Compose setup for:

- **HashiCorp terraform-mcp-server** in `streamable-http` mode (registry/docs).
- **Serena MCP** in SSE mode with the workspace mounted for code-aware `.tf` edits.

Both bind to `127.0.0.1` by default so teammates can spin them up safely with a shared `.env`.

## Quick start

```bash
cp .env.example .env
# (optional) edit .env to set TFE_TOKEN if you need authenticated registry access
docker compose up -d  # starts both terraform-mcp and serena-mcp
docker compose ps
# host-side checks (terraform MCP health, Serena SSE):
curl -sSf http://127.0.0.1:${MCP_PORT:-8080}/health
curl -I http://127.0.0.1:${SERENA_MCP_PORT:-9121}/sse
```

Endpoints (host):

- Terraform MCP health: `http://127.0.0.1:${MCP_PORT:-8080}/health`
- Terraform MCP endpoint: `http://127.0.0.1:${MCP_PORT:-8080}${MCP_ENDPOINT:-/mcp}`
- Serena MCP SSE: check container logs for the printed SSE path (commonly `http://127.0.0.1:${SERENA_MCP_PORT:-9121}/sse`)
- Serena dashboard: `http://127.0.0.1:${SERENA_DASHBOARD_PORT:-24282}`

## Files

- `compose.yaml` – HashiCorp terraform-mcp-server in `streamable-http` mode; Serena MCP in SSE mode with workspace mounted; both bound to localhost.
- `.env.example` – defaults for ports/endpoints/CORS/auth, Serena ports, and TZ.
- `AGENTS.md` – how these MCPs fit into our agent setup (Cursor notes for both).
- `ROADMAP.md` – future improvements (TLS, tests, QoL).

## Why this setup

- **Safe by default**: published only on `127.0.0.1`; Terraform MCP uses strict CORS defaults.
- **Env-driven**: drop-in `.env` to change port/path/origins/auth without editing compose.
- **Repeatable**: pinned images and explicit commands.
- **Workspace-aware**: Serena runs with the repo mounted for code edits.
- **Tested**: stack verified locally with curl against Terraform health and Serena SSE.

## Cursor notes

- Terraform MCP: point Cursor at `http://127.0.0.1:${MCP_PORT:-8080}${MCP_ENDPOINT:-/mcp}` (HTTP MCP support required). Keep host binding on `127.0.0.1`.
- Serena MCP: this compose uses SSE transport on `${SERENA_MCP_PORT:-9121}`. Check `docker logs -f serena-mcp` for the exact SSE URL/path that Serena prints, then configure Cursor’s HTTP/SSE MCP server to that URL.

### Example `~/.cursor/mcp.json` (defaults from `.env.example`)

```json
{
  "mcpServers": {
    "terraform-mcp": {
      "type": "http",
      "url": "http://127.0.0.1:8080/mcp"
    },
    "serena-mcp": {
      "type": "sse",
      "url": "http://127.0.0.1:9121/sse"
    }
  }
}
```

Adjust ports or endpoint if you change `MCP_PORT`, `MCP_ENDPOINT`, or `SERENA_MCP_PORT` in `.env`.

## Optional: add TLS locally

If you want HTTPS for local testing, we can add a Caddy/Traefik sidecar to terminate TLS on `https://localhost` while keeping the MCP containers private. See `ROADMAP.md`.

## Stopping

```bash
docker compose down
```
