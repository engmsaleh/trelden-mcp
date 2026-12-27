# Install the Trelden Plant MCP servers

Both servers are hosted. There is nothing to clone, build or run, and no API key or account is needed.

| Name | URL | Transport |
| --- | --- | --- |
| `trelden-plant-checks` | `https://trelden.com/mcp` | Streamable HTTP |
| `trelden-plant-design` | `https://trelden.com/mcp/design` | Streamable HTTP |

## Cline

Merge these entries into the `mcpServers` object in `cline_mcp_settings.json`. Leave existing servers unchanged. Keep `type`, because Cline assumes the older SSE transport without it.

```json
{
  "mcpServers": {
    "trelden-plant-checks": {
      "type": "streamableHttp",
      "url": "https://trelden.com/mcp"
    },
    "trelden-plant-design": {
      "type": "streamableHttp",
      "url": "https://trelden.com/mcp/design"
    }
  }
}
```

Do not add tools to `autoApprove`. Each call sends its inputs to Trelden, so the user should approve it.

## Check the connection

List the tools. Checks has three: `inspect_pcf`, `check_line_list` and `check_pid_register`. Design has seven: `generate_pfd`, `balance_streams`, `size_pipe`, `layout_pipe_rack`, `design_equipment`, `pipe_takeoff` and `find_engineering_rules`.

HTTP 405 means the client is using SSE. Set the transport to Streamable HTTP. HTTP 429 means the shared limit of 30 requests per minute was reached. Wait for the indicated retry interval.
