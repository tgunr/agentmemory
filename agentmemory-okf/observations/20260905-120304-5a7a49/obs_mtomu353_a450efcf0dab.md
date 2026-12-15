---
type: CommandRun
title: Inspect hermes mcp test usage
description: Attempting to verify schema for memory_action_create via terminal
resource: agentmemory://observation/obs_mtomu353_a450efcf0dab
tags: ["MCP (Model Context Protocol)", "gateway restart", "module mismatch", "sys.modules", "commandrun"]
timestamp: 2026-09-05T17:04:01.378704+00:00
source: agentmemory
session_id: 20260905_120304_5a7a49
importance: 4
confidence: 1
---
# Summary

The agent attempted to inspect the MCP testing schema but encountered a usage error. Additionally, the terminal output flagged a potential environment inconsistency where running gateways might be using outdated modules.

## Facts
- The command `hermes mcp test` failed because it requires a 'name' argument.
- A warning was issued regarding a potential mismatch between updated code and running gateways due to a missing restart.
- The system suggests running `hermes update` or `hermes gateway restart` to resolve mixed sys.modules issues.

## Concepts
- MCP (Model Context Protocol)
- gateway restart
- module mismatch
- sys.modules

_Importance: 4 · Confidence: 1_
