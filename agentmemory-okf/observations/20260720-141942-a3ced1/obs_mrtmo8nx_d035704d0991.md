---
type: file_write
title: Wrote opencode MCP schema reference into skill
description: Condensed MCP local/remote config schema and ConfigInvalidError structure saved to references/mcp-schema.md
resource: agentmemory://observation/obs_mrtmo8nx_d035704d0991
tags: ["opencode MCP config", "JSONC schema validation", "McpLocalConfig", "McpRemoteConfig", "ConfigInvalidError", "skill references directory", "file_write"]
timestamp: 2026-07-20T19:38:54.810650+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 4
confidence: 1
---
# Summary

A reference markdown document was created to distill the opencode MCP configuration schema for future config debugging. It documents required and optional fields for local and remote MCP servers plus the exact shape of config validation errors. This matters because it gives a fast, reliable way to diagnose malformed MCP server entries and distinguish real config errors from stale cached errors.

## Facts
- File written to /Users/davec/.hermes/skills/config/opencode-config/references/mcp-schema.md in skill opencode-config.
- Source condensed from https://opencode.ai/config.json, covering McpLocalConfig, McpRemoteConfig, and McpOAuthConfig definitions used in the mcp block of ~/.config/opencode/opencode.jsonc.
- McpLocalConfig requires type enum local and command as an array of strings (not a bare string); additionalProperties is false, so unknown keys are hard errors; optional fields include cwd, environment for env vars, enabled, and timeout in integer ms greater than 0.
- McpRemoteConfig requires type enum remote and url string; optional enabled and headers; additionalProperties is false.
- ConfigInvalidError body contains data.path and data.issues, where each issue has a path array pinning the offending server/key and a message; the renderer wraps errors via wrapClientError, so stack frames around "at request" are not the real cause.
- Warning recorded that a cached error's "got" object may lag the on-disk file; re-read the file and run the validator before concluding it is stale cache, and restart the desktop app if the file is correct.

## Concepts
- opencode MCP config
- JSONC schema validation
- McpLocalConfig
- McpRemoteConfig
- ConfigInvalidError
- skill references directory

## Files
- `/Users/davec/.hermes/skills/config/opencode-config/references/mcp-schema.md`

_Importance: 4 · Confidence: 1_
