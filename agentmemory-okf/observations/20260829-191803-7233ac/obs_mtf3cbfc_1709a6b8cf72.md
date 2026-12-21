---
type: CommandRun
title: MCP reload subcommand unsupported in Hermes CLI
description: Attempted to reload MCP servers via hermes_cli.main; the CLI rejected the action.
resource: agentmemory://observation/obs_mtf3cbfc_1709a6b8cf72
tags: ["hermes mcp CLI", "MCP server management", "argparse subcommand validation", "commandrun"]
timestamp: 2026-08-30T00:48:24.020415+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

The attempted MCP reload operation failed because the installed Hermes CLI has no reload subcommand. This means a different supported MCP management command or restart mechanism must be used instead.

## Facts
- Command was run from ~/.hermes/hermes-agent using the project virtualenv Python module hermes_cli.main with the mcp reload arguments.
- The CLI printed an argparse error: invalid choice: 'reload' for argument mcp_action.
- Supported mcp subcommands are serve, add, remove, rm, list, ls, test, configure, config, login, reauth, picker, catalog, and install.
- The command produced exit status 2 for the hermes mcp invocation; the outer shell command completed with exit_code 0.

## Concepts
- hermes mcp CLI
- MCP server management
- argparse subcommand validation

_Importance: 3 · Confidence: 1_
