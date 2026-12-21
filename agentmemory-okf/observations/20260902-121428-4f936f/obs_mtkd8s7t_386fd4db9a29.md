---
type: Error
title: Memory add rejected: capacity full
description: post_tool_call hook, memory tool, add action
resource: agentmemory://observation/obs_mtkd8s7t_386fd4db9a29
tags: ["memory consolidation", "Hermes quick commands", "optimize.py --apply-last", "error"]
timestamp: 2026-09-02T17:24:26.196181+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 5
confidence: 1
---
# Summary

Attempted to record newly installed Hermes quick commands (/apply, /apply-show) into memory, but the write was rejected because the store is nearly full. The agent must consolidate overlapping or stale entries using replace/remove before the add can succeed. The commands are installed via the Hermes CLI because the patch tool blocks direct config.yaml edits.

## Facts
- Memory store at 3,939/4,096 chars; adding a 473-char entry would exceed the limit
- Failed entry: /apply and /apply-show quick commands installed 2026-09-02 via hermes config set quick_commands.apply.*
- /apply runs optimize.py --apply-last (applies immediately, NOT a dry-run; flips mcp_servers flags, prints /model command)
- /apply-show runs --last (show-only, safe inspection)
- Patch tool refuses config.yaml edits; CLI is the sanctioned path for quick commands
- Must consolidate memory using replace or remove before retrying the add

## Concepts
- memory consolidation
- Hermes quick commands
- optimize.py --apply-last

_Importance: 5 · Confidence: 1_
