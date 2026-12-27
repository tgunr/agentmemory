---
type: CommandRun
title: Inspect MCP stderr logs for repeated errors
description: ~/.hermes/logs/mcp-stderr.log tail and distinct first-token counts
resource: agentmemory://observation/obs_muo0mob9_ce80b2b60b03
tags: ["MCP server startup", "health check polling loop", "dependency resolution loop", "commandrun"]
timestamp: 2026-09-30T11:22:06.354525+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

Inspected the MCP stderr log to diagnose noise. All configured MCP servers (redmine, docmost, apple-mcp, sequential-thinking, homebrew) started successfully, but the log is dominated by repeated fetch-failed health checks on ports 3025-3035 and repeated dependency lockfile resolution, suggesting a polling/retry loop worth investigating. Homebrew's node process also warns about missing localStorage file.

## Facts
- MCP servers started successfully: redmine (90 tools), docmost, apple-mcp (contacts/notes/messages/mail/reminders/websearch/calendar/maps), sequential-thinking, homebrew
- Repeated errors: "Error checking 127.0.0.1:3025-3035: fetch failed" about 1216-1218 times each, indicating a health-check/polling loop against ports 3025-3035
- "Saved lockfile" and "Resolving dependencies" repeated ~887 times, indicating a dependency resolution loop
- Homebrew node process emits ExperimentalWarning: localStorage not available (no --localstorage-file)
- Log file ~/.hermes/logs/mcp-stderr.log contains ~11550 blank lines among entries

## Concepts
- MCP server startup
- health check polling loop
- dependency resolution loop

## Files
- `~/.hermes/logs/mcp-stderr.log`

_Importance: 4 · Confidence: 1_
