---
type: CommandRun
title: Validate opencode MCP config against McpLocalConfig schema
description: Node script compares each cfg.mcp entry to schema properties; PASS
resource: agentmemory://observation/obs_mrtmmbtq_4604c4969bcc
tags: ["opencode configuration", "MCP server config", "JSON schema validation", "McpLocalConfig", "commandrun"]
timestamp: 2026-07-20T19:37:25.595099+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

A Node one-liner validated the MCP server entries in the local opencode config against the McpLocalConfig JSON schema definition. All three configured servers (agentmemory, comfyui, mcp-router) passed the structural checks. This confirms the config conforms before use; note the validator treats presence of an `env` key as an error for local MCP configs.

## Facts
- Config file read: /Users/davec/.config/opencode/opencode.jsonc (parsed as JSON via JSON.parse)
- Schema file read: /tmp/opencode_schema.json, definition $.defs.McpLocalConfig
- Allowed keys derived from Object.keys(def.properties); allowed `type` values from def.properties.type.enum
- Checks performed per MCP server: `type` defined and in enum, `command` is an array, `env` must be undefined (flagged as "invalid env key"), and no keys outside allowed properties
- Result: VERIFY PASS — 3 mcp servers valid: agentmemory, comfyui, mcp-router
- Exit code 0, no errors

## Concepts
- opencode configuration
- MCP server config
- JSON schema validation
- McpLocalConfig

## Files
- `/Users/davec/.config/opencode/opencode.jsonc`
- `/tmp/opencode_schema.json`

_Importance: 5 · Confidence: 1_
