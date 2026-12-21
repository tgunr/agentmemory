---
type: CommandRun
title: hermes mcp configure fails non-interactively for multiple MCP servers
description: Ran in home directory attempting to configure redmine, docmost, apple-mcp, iMCP, browser-tools, agentmemory
resource: agentmemory://observation/obs_muqigp7i_38f93b7a3fc1
tags: ["MCP server configuration", "hermes CLI interactive terminal requirement", "non-interactive shell automation limitation", "commandrun"]
timestamp: 2026-10-02T05:16:53.020363+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Attempted to batch-configure six MCP servers via the hermes CLI, but the mcp configure subcommand requires an interactive terminal, so all six calls failed identically. This indicates hermes mcp configure cannot be scripted or automated in a non-interactive shell.

## Facts
- Command looped over 6 MCP server names: redmine, docmost, apple-mcp, iMCP, browser-tools, agentmemory
- Every invocation returned: Error: 'hermes mcp configure' requires an interactive terminal.
- Exit code was 0 despite all commands erroring
- Command used head -3 and head -40 to truncate output

## Concepts
- MCP server configuration
- hermes CLI interactive terminal requirement
- non-interactive shell automation limitation

## Files
- `/home`

_Importance: 3 · Confidence: 1_
