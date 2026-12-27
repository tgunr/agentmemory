---
type: Error
title: Patch failed: missing required file path
description: post_tool_call hook for patch tool returned {"error": "path required"}
resource: agentmemory://observation/obs_mtf460to_2aa24b970ae1
tags: ["MCP server config", "YAML enabled flag insertion", "patch tool error: path required", "error"]
timestamp: 2026-08-30T01:11:29.960224+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A patch tool call attempted to replace the block of Python code that manages `enabled:` values in an MCP server configuration file. The replacement adds detection of servers that lack an `enabled:` key and inserts one immediately after each server header, preserving the previous behavior of flipping existing keys. The call failed with `{"error": "path required"}` because no file path was supplied, so nothing was modified.

## Facts
- Tool invoked: patch with mode "replace"
- Error output: {"error": "path required"} — no file path was provided
- Intended change: extend MCP server config handling to insert missing `enabled:` keys after server headers, in addition to flipping existing ones
- New logic computes `missing_enabled` from `servers` and `flips_by_name`, defaults missing servers to enabled (true)
- Insertion target line format: `{current_indent}  enabled: {new_val}\n` right after a `name:` server header under `mcp_servers:`
- No changes were written because the patch aborted before reaching CONFIG_PATH.write_text

## Concepts
- MCP server config
- YAML enabled flag insertion
- patch tool error: path required

## Files
- `CONFIG_PATH`

_Importance: 5 · Confidence: 1_
