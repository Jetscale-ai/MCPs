# Roadmap

What we want next for a smooth, team-shareable MCP stack.

## Near term

- Add optional TLS terminator sidecar (Caddy/Traefik) for `https://localhost` while keeping backend bound to `127.0.0.1`.
- Ship a Cursor MCP config snippet for HTTP endpoints (version-aware).
- Provide lightweight smoke test script to check `/health` and a simple MCP call.
- Add Makefile shortcuts (`make up`, `make down`, `make logs`).
- Consider a tiny healthcheck helper container (with curl) for terraform-mcp since the base image is distroless.

## Medium term

- Pre-bake Serena config examples (e.g., mounted config file) and Terraform-LSP tuning docs.
- Document Cursor config snippets per-version for both Terraform MCP (HTTP) and Serena MCP (SSE).
- Offer presets for wider CORS/host binding when needed (clearly marked unsafe for default).

## Later ideas

- CI job that runs `docker compose config --quiet` and a healthcheck curl to catch drift.
- Optional Vault integration for sourcing `TFE_TOKEN` securely during `docker compose up`.
