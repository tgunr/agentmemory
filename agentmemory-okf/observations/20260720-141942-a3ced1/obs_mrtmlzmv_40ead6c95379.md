---
type: CommandRun
title: Node validation of opencode MCP config fails on $defs escaping
description: Inline node -e script crashed before validating mcp servers
resource: agentmemory://observation/obs_mrtmlzmv_40ead6c95379
tags: ["shell variable expansion", "JSON Schema $defs lookup", "opencode MCP configuration", "node -e inline script", "McpLocalConfig validation", "commandrun"]
timestamp: 2026-07-20T19:37:09.795304+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 4
confidence: 1
---
# Summary

A verification one-liner intended to confirm the opencode MCP server definitions in opencode.jsonc match the McpLocalConfig JSON schema crashed with a TypeError because the shell expanded the literal `$defs` to an empty string. As a result no MCP entries were actually validated, and the check must be re-run with the dollar sign escaped or via a script file.

## Facts
- Ran a `node -e` one-liner that reads /Users/davec/.config/opencode/opencode.jsonc and validates each entry in cfg.mcp against the McpLocalConfig definition ($defs) from /tmp/opencode_schema.json
- Validation checks performed per server: type is present and in type enum, command is an Array, env key is undefined, and no unknown properties beyond allowed keys
- Script exited with code 1: TypeError: Cannot read properties of undefined (reading 'McpLocalConfig') at [eval]:1:264
- Root cause: shell double-quote expansion consumed `$defs`, so the source line became `Object.keys(sch).filter(k=>k==="")`; defKey became undefined and sch[defKey].McpLocalConfig threw
- Node.js v22.22.3 was the runtime
- Fix requires escaping or avoiding `$defs` in the shell string (e.g. single-quoted heredoc or script file)

## Concepts
- shell variable expansion
- JSON Schema $defs lookup
- opencode MCP configuration
- node -e inline script
- McpLocalConfig validation

## Files
- `/Users/davec/.config/opencode/opencode.jsonc`
- `/tmp/opencode_schema.json`

_Importance: 4 · Confidence: 1_
