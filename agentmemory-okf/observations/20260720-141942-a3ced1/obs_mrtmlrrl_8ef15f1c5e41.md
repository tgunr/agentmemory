---
type: Error
title: MCP config validation script failed: shell expanded $defs to empty string
description: Node one-liner validating opencode.jsonc MCP servers against /tmp/opencode_schema.json McpLocalConfig failed at schema lookup
resource: agentmemory://observation/obs_mrtmlrrl_8ef15f1c5e41
tags: ["shell variable expansion in double quotes", "JSON Schema $defs", "opencode.jsonc MCP config validation", "node -e quoting pitfalls", "McpLocalConfig schema", "error"]
timestamp: 2026-07-20T19:36:59.597762+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 3
confidence: 1
---
# Summary

The MCP server validation one-liner never ran its checks because the shell expanded the $defs token inside the double-quoted node -e argument to an empty string, making the schema lookup undefined. The fix is to escape the dollar sign (\$defs or '"$defs"'), single-quote the script, or read the $defs key via a variable-free access such as sch.$defs. The config file itself was read successfully; only the schema key access broke.

## Facts
- Command: node -e with a script reading /Users/davec/.config/opencode/opencode.jsonc and /tmp/opencode_schema.json
- Script validates each cfg.mcp entry: required type field, type in enum, command is Array, no env key, no unknown keys vs McpLocalConfig properties
- Error: TypeError: Cannot read properties of undefined (reading 'McpLocalConfig') at [eval]:1:209
- Root cause: the double-quoted shell argument contained $defs, which the shell expanded to an empty string, so the script executed sch[""].McpLocalConfig instead of sch["$defs"].McpLocalConfig
- Exit code 1; Node.js v22.22.3
- No validation output was produced (no VERIFY PASS / VERIFY FAIL)

## Concepts
- shell variable expansion in double quotes
- JSON Schema $defs
- opencode.jsonc MCP config validation
- node -e quoting pitfalls
- McpLocalConfig schema

## Files
- `/Users/davec/.config/opencode/opencode.jsonc`
- `/tmp/opencode_schema.json`

_Importance: 3 · Confidence: 1_
