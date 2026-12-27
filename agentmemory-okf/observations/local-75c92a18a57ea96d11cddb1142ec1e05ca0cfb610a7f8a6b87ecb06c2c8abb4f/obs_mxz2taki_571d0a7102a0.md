---
type: CommandRun
title: Inspect MCP servers in stored system prompt and running processes
description: Post-tool-call observation querying ~/.hermes/state.db and listing processes
resource: agentmemory://observation/obs_mxz2taki_571d0a7102a0
tags: ["MCP server registry", "system prompt tool_search description", "SQLite state.db inspection", "process monitoring", "commandrun"]
timestamp: 2026-12-22T19:07:49.314705+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic script queried the latest system prompt from ~/.hermes/state.db to verify which MCP servers are registered in the tool_search function description, then listed running MCP-related processes. The prompt confirms all six target MCP servers are present with nine total tool groups, and active processes show docmost-mcp, agentmemory, and basic-memory running alongside socat port forwards.

## Facts
- Terminal command ran successfully (exit_code 0, duration 631ms)
- Latest stored system prompt tool_search description is 7244 characters
- All six MCP servers (zen, redmine, ollama-router, docmost, agentmemory, cloudflare) are listed in the tool_search description
- Nine tool groups found in prompt: agentmemory, desktop_ui, docmost, ollama-router, personal_assistant, redmine, reminders_kanban, whiteboard, zen
- Running processes include multiple docmost-mcp and agentmemory standalone.mjs instances, basic-memory python3, and socat listeners on ports 9701 and 9703
- Command was auto-approved via a previously saved 'always' approval for script execution via heredoc

## Concepts
- MCP server registry
- system prompt tool_search description
- SQLite state.db inspection
- process monitoring

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
