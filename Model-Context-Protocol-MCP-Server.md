Comics Now! includes a native **Model Context Protocol (MCP)** server (`mcp/comics_mcp/server.py`), allowing LLM assistants (Claude Desktop, Claude Code, Cursor, Gemini CLI) to interact directly with your comic library.

## MCP Overview
The MCP server communicates locally with Comics Now! as an admin, giving your AI agent the ability to:
- Curate reading orders and build reading lists automatically based on comic book crossover events.
- Visually identify un-tagged comics from native cover page scans.
- Run read-only SQLite queries across your library.
- Safely call REST endpoints with built-in protection against destructive file operations (`COMICS_ALLOW_DESTRUCTIVE=0` by default).

## MCP Setup & Launcher
1. Install Python dependencies:
   ```bash
   cd mcp
   python3 -m venv .venv
   ./.venv/bin/pip install -r requirements.txt
   cp .env.example .env
   ```
2. Start the server (default `stdio` mode):
   ```bash
   bash mcp/run.sh
   # Or via npm
   npm run mcp
   ```

**Network mode**: The default `stdio` transport has no listening port. For network transports (e.g. remote use or SSE), set `MCP_TRANSPORT=sse` (or `streamable-http`), plus `MCP_HOST` and `MCP_PORT` in `mcp/.env` — `run.sh` loads that file automatically.

## MCP Configuration & Environment Variables

All runtime behavior is controlled by environment variables loaded from `mcp/.env`:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `COMICS_BASE_URL` | `http://localhost:3000` | Base URL of Comics Now! for API calls. |
| `GVE_BASE_URL` | `http://localhost:3100` | Base URL of the GVE Now! (Guided View Editor) companion app. |
| `COMICS_DB_PATH` | `/opt/comics-now/comics-now.db` | Absolute path to SQLite DB used by the read-only `query_db` tool. |
| `COMICS_ALLOW_DESTRUCTIVE` | `0` | Set to `1` to permit destructive operations (file deletes, renames, migrations). |
| `COMICS_TIMEOUT` | `60` | HTTP request timeout in seconds. |
| `COMICS_EXTRA_HEADERS` | `{}` | JSON string of extra headers (e.g. Cloudflare Service Tokens `{"CF-Access-Client-Id":"...","CF-Access-Client-Secret":"..."}`). |
| `MCP_TRANSPORT` | `stdio` | Transport protocol: `stdio` (local subprocess) or `sse` / `streamable-http` (network). |
| `MCP_HOST` | `127.0.0.1` | Network bind address. Set to `0.0.0.0` for LAN accessibility. |
| `MCP_PORT` | `8000` | Port for SSE/network transport (e.g. `3018`). |
| `MCP_DISABLE_DNS_REBINDING` | `0` | Set to `1` when accessing via local LAN or reverse proxy. |

## GVE Now Companion Integration

Comics Now! integrates natively with **GVE Now!** (port `3100`) for visual guided view editing. The MCP server provides dedicated tools that query GVE Now! under the hood:
* `inspect_guided_page(comic_id, page)`: Returns page image with panel bounding boxes and reading order badges alongside raw coordinates.
* `get_guided_page_data(comic_id, page)`: Retrieves page dimensions and sequence items from GVE.
* `apply_guided_page_fix(comic_id, page, items, order)`: Pushes validated speech/panel coordinates and reading orders directly to GVE Now with automatic backup.
* `reorder_guided_page(comic_id, page, order)`: Reorders panel and dialogue sequence without changing coordinates.

If GVE Now! is hosted on a different port, host, or behind a reverse proxy, set `GVE_BASE_URL` in `mcp/.env`:
```ini
GVE_BASE_URL=http://localhost:3100
# Or remote instance:
# GVE_BASE_URL=https://gve.example.com
```

## Changing the Port & Systemd Service

When running Comics Now MCP in the background as a Linux systemd service (e.g. `comics-mcp.service` on port `3018`):

### 1. Systemd Service Definition (`/etc/systemd/system/comics-mcp.service`)
```ini
[Unit]
Description=Comics Now! MCP Server (SSE on port 3018)
After=network.target

[Service]
Type=simple
User=comicsnow
WorkingDirectory=/opt/comics-now/mcp
Environment=MCP_TRANSPORT=sse
Environment=MCP_HOST=0.0.0.0
Environment=MCP_PORT=3018
Environment=MCP_DISABLE_DNS_REBINDING=1
EnvironmentFile=/opt/comics-now/mcp/.env
ExecStart=/opt/comics-now/mcp/.venv/bin/python -m comics_mcp.server
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 2. Changing the Listening Port
To change the port (e.g. from `3018` to another port):
1. Update `Environment=MCP_PORT=<NEW_PORT>` in `/etc/systemd/system/comics-mcp.service` (or `MCP_PORT=<NEW_PORT>` in `/opt/comics-now/mcp/.env`).
2. Reload systemd and restart the service:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart comics-mcp.service
   ```
3. Verify the service is listening on the new port:
   ```bash
   curl -I http://localhost:<NEW_PORT>/sse
   systemctl status comics-mcp.service
   ```
4. If using Homepage dashboard or a reverse proxy, update the port in your configuration:
   * In `/var/lib/homepage/config/services.yaml`:
     ```yaml
     - Comics MCP:
         href: http://<YOUR_SERVER_IP>:<NEW_PORT>/sse
     ```

## Client Configuration

### Claude Code:
```bash
claude mcp add comics-now -- /path/to/comics-now/mcp/run.sh
```

### Claude Desktop (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "comics-now": {
      "command": "/path/to/comics-now/mcp/run.sh"
    }
  }
}
```

### Gemini CLI (`~/.gemini/settings.json`):
```json
{
  "mcpServers": {
    "comics-now": {
      "command": "/path/to/comics-now/mcp/run.sh"
    }
  }
}
```

## AI Capabilities
- **Web URL Metadata Extraction & Tagging (`tag_comic_from_url`, `extract_metadata_from_url`)**:
  Ask the AI: *"Tag comic #412 using this League of Comic Geeks / Comic Vine / Fandom URL."* The MCP server scrapes clean markdown via Jina Reader, synthesizes canonical ComicInfo fields via Gemini AI, writes the tags directly to the comic file (sidecar XML, CBZ archive, or DB), and tracks requests against your daily Gemini quota counter.
- **Visual Cover Tagging (`get_cover_image`, `tag_workflow`, `set_tags`)**:
  The AI extracts native resolution cover art, inspects logos, issue numbers, and trade dress, searches the web to verify the exact issue, and writes ComicInfo metadata.
- **Reading List Generation (`create_reading_lists_bulk`)**:
  Ask the AI: *"Create a reading list for the Batman: Knightfall crossover in chronological order."* The AI queries your library, resolves comic IDs, and builds the sorted reading list automatically.
- **Safe SQL Queries (`query_db`)**:
  Runs read-only `SELECT` / `PRAGMA` queries to inspect library statistics, missing issues, or unread counts.
