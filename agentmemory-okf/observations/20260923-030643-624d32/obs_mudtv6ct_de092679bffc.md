---
type: CommandRun
title: Hermes CLI config and tools help output
description: Inspected Hermes Agent CLI subcommands for configuration and tool management
resource: agentmemory://observation/obs_mudtv6ct_de092679bffc
tags: ["Hermes CLI", "configuration management", "toolset enable and disable", "MCP tool naming", "commandrun"]
timestamp: 2026-09-23T08:15:03.913723+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 2
confidence: 1
---
# Summary

The agent inspected the Hermes CLI to understand configuration and tool management commands. The output confirmed available config subcommands and tool enable/disable behavior, including MCP tool naming and an interactive tools UI.

## Facts
- hermes config supports show, edit, get, set, unset, path, env-path, check, and migrate.
- hermes tools supports list, disable, enable, and post-setup, with a --summary option that prints enabled tools per platform and exits.
- Built-in toolsets use plain names such as web and memory, while MCP tools use server:tool notation such as github:create_issue.
- Running hermes tools with no subcommand opens an interactive configuration UI.
- The command exited with code 0 after combining stdout and stderr.

## Concepts
- Hermes CLI
- configuration management
- toolset enable and disable
- MCP tool naming

_Importance: 2 · Confidence: 1_
