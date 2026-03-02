## Cursor Cloud specific instructions

### Overview

This is a Go 1.24 MCP server for Xiaohongshu (RedNote). It uses `go-rod` for headless Chrome browser automation and exposes both a REST API and an MCP Streamable HTTP endpoint on port **18060**.

### Running the service

```bash
# Headless mode (default)
ROD_BROWSER_BIN=/usr/local/bin/google-chrome go run .

# With browser UI
ROD_BROWSER_BIN=/usr/local/bin/google-chrome go run . -headless=false
```

The `ROD_BROWSER_BIN` env var must point to the Chrome binary in this environment (`/usr/local/bin/google-chrome`). Without it, `go-rod` will attempt to auto-download Chromium, which is slower.

### Standard dev commands

See `CLAUDE.md` for code-style rules. Key commands:

- **Test:** `go test ./...`
- **Vet:** `go vet ./...`
- **Build:** `go build -o xiaohongshu-mcp .`
- **Format:** `gofmt -w .` (required after every code change per CLAUDE.md)
- **Run:** `go run .` (listens on `:18060`)

### Verifying the server

```bash
# Health check
curl http://localhost:18060/health

# MCP initialize
curl -X POST http://localhost:18060/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}},"id":1}'
```

### Gotchas

- Most MCP tools and API endpoints require an authenticated Xiaohongshu session (`cookies.json`). Without it, `check_login_status` returns `is_logged_in: false` and data-fetching tools will fail. Login requires scanning a QR code with the Xiaohongshu mobile app, which cannot be done headlessly.
- The server spawns a headless Chrome process. If the server is killed uncleanly, orphan Chrome processes may linger. Check with `ps aux | grep chrome` if port 18060 is unexpectedly busy.
- Build artifacts (`xiaohongshu-mcp` binary) should be cleaned up after testing per CLAUDE.md rules.
