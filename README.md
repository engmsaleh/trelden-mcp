# Trelden Plant MCP servers

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-engmsaleh-trelden-mcp-92622718/badge.svg)](https://www.tensorblock.co/mcp/servers/github-engmsaleh-trelden-mcp-92622718)

Connect your MCP client to either of these free, hosted engineering tools. Both support Streamable HTTP without a Trelden account, API key or desktop installation.

| Server | Remote URL | What it does |
| --- | --- | --- |
| [Trelden Plant Checks](checks/server.json) | https://trelden.com/mcp | Inspect piping component files (PCF), check line lists and compare a P&ID register with an exported model list. |
| [Trelden Plant Design](design/server.json) | https://trelden.com/mcp/design | Draft process flow diagrams, balance streams, size liquid piping, explore rack and vessel layouts, estimate quantities and find rule references. |

## Connect

In a client that supports remote MCP, add a server, choose Streamable HTTP, paste one URL and select no authentication. Use the [configuration example](mcp.example.json) for clients that accept an mcpServers object with HTTP entries. Merge just the entries you want into your configuration.

Ask the client to list tools. For Checks you should see `inspect_pcf`, `check_line_list` and `check_pid_register`. For Design you should see `generate_pfd`, `balance_streams`, `size_pipe`, `layout_pipe_rack`, `design_equipment`, `pipe_takeoff` and `find_engineering_rules`.

## Gemini CLI

Install both hosted servers together with a current version of Gemini CLI.

```sh
gemini extensions install https://github.com/engmsaleh/trelden-mcp
```

Review the two URLs before confirming. Restart Gemini CLI and run `/mcp` to see the tools.
Skip this step if you already added both servers manually. The extension configures the two remote connections. It includes no executable, credentials, prompts or automatic consent.
Use approved nonconfidential inputs only. Review [how Trelden handles inputs](https://trelden.com/privacy#checks) before calling a tool.

### Qwen Code

Qwen Code installs the same extension.

```sh
qwen extensions install https://github.com/engmsaleh/trelden-mcp
```

The manifest uses `httpUrl` on purpose. Gemini CLI's validator suggests `url` with `type`, but Qwen Code 0.32.0 reads that form as SSE and cannot connect.

## Cursor and VS Code

Use the install buttons on [trelden.com/plugins](https://trelden.com/plugins). Cursor is now called Grok Build. This repository is also a plugin for it, defined by [mcp.json](mcp.json) and [.cursor-plugin/plugin.json](.cursor-plugin/plugin.json).

## Other clients

| Client | Where to add the servers | Remote entry |
| --- | --- | --- |
| Devin Desktop (formerly Windsurf) | `~/.config/devin/mcp_config.json`, under `mcpServers` | `{ "url": "…", "transport": "http" }` |
| Cline | `cline_mcp_settings.json`, under `mcpServers` ([full steps](llms-install.md)) | `{ "type": "streamableHttp", "url": "…" }` |
| Zed | `settings.json`, under `context_servers` | `{ "url": "…" }` |
| Mistral Vibe (formerly Le Chat) | Connectors, Add Connector, Custom MCP Connector | Name and URL |

## Try a synthetic example

- Checks — “Create a fictional line list with two rows sharing a line number. Show me the rows and ask before checking the list. Explain any findings and skipped checks.”
- Design — “Estimate the bore for a fictional water line at 18 cubic metres per hour and a target velocity of 2 metres per second. Show me your assumptions and ask before sending inputs.”

## Data and limits

The AI host and Trelden process the submitted text. Use synthetic or approved nonconfidential inputs only. Obtain the user's permission for the specific inputs before setting `acceptHostedProcessing` to true. Do not send customer files, secrets or sensitive project records. The hosted tools share a rate limit. If you receive HTTP 429, wait for the indicated retry interval.

These are preliminary engineering aids. A qualified engineer must check results, assumptions and applicable requirements before use. This repository contains connection metadata and examples only.

[Browser tools](https://trelden.com/tools) · [Privacy](https://trelden.com/privacy) · [Terms](https://trelden.com/terms) · [Contact](mailto:hello@trelden.com)

Copyright © 2026 Trelden. The manifests and documentation in this repository are released under the [MIT License](LICENSE). The licence does not cover the Trelden name or the logo in `assets/`. The hosted servers are proprietary and governed by the [Terms](https://trelden.com/terms).
