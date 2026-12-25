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

## Try a synthetic example

- Checks — “Create a fictional line list with two rows sharing a line number. Show me the rows and ask before checking the list. Explain any findings and skipped checks.”
- Design — “Estimate the bore for a fictional water line at 18 cubic metres per hour and a target velocity of 2 metres per second. Show me your assumptions and ask before sending inputs.”

## Data and limits

The AI host and Trelden process the submitted text. Use synthetic or approved nonconfidential inputs only. Obtain the user's permission for the specific inputs before setting `acceptHostedProcessing` to true. Do not send customer files, secrets or sensitive project records. The hosted tools share a rate limit. If you receive HTTP 429, wait for the indicated retry interval.

These are preliminary engineering aids. A qualified engineer must check results, assumptions and applicable requirements before use. This repository contains connection metadata and examples only.

[Browser tools](https://trelden.com/tools) · [Privacy](https://trelden.com/privacy) · [Terms](https://trelden.com/terms) · [Contact](mailto:hello@trelden.com)

Copyright © 2026 Trelden. All rights reserved. Proprietary.
