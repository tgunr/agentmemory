---
type: Error
title: Memory replace rejected: over 4,096 char limit
description: post_tool_call hook, memory target, replace operation
resource: agentmemory://observation/obs_mtf3y09c_dc6618646f3b
tags: ["MCP profile configuration", "Hermes desktop app", "classify skill bug", "memory capacity limit", "error"]
timestamp: 2026-08-30T01:05:15.979703+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A memory edit attempted to replace outdated profile documentation (desktop Hermes on develop profile) with corrected active-profile details and a classify skill bug report, but the write was rejected because memory would exceed its 4,096 character cap. The user must remove or shorten existing entries before retrying.

## Facts
- Memory replace operation failed: result would be 4,201/4,096 chars, exceeding the limit.
- Corrected detail: Desktop Hermes MCP panel reflects profiles/<active>/config.yaml where active is the lit house icon; it is the DEFAULT profile, not develop/ai.
- Editing root/develop/ai configs does not change the panel because Desktop spawns a per-profile serve process; edit the active profile's config.
- BUG: classify skill apply_classify.py only flips enabled: for servers with an explicit key; servers lacking it (canva, desktop-commander in default) default ON and are silently skipped.
- Fix: explicitly write enabled: false for every server not in the keep-set.
- Reload command is /reload-mcp now in chat; hermes mcp reload does not exist.

## Concepts
- MCP profile configuration
- Hermes desktop app
- classify skill bug
- memory capacity limit

## Files
- `memory`

_Importance: 5 · Confidence: 1_
