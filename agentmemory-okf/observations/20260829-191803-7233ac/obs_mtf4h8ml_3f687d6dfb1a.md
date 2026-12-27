---
type: FileRead
title: Read apply_classify.py enabled-flag flip logic
description: Lines 54-95 of MCP server config apply script
resource: agentmemory://observation/obs_mtf4h8ml_3f687d6dfb1a
tags: ["YAML config patching", "MCP server toggles", "dry-run mode", "fileread"]
timestamp: 2026-08-30T01:20:13.288998+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The observed section implements comparison between current and suggested MCP server enabled states. It handles absent `enabled` keys as enabled, plans flips, and identifies servers needing new `enabled` lines while preserving config formatting.

## Facts
- Absent `enabled` key is treated as enabled (True), so servers can be disabled correctly.
- `flips` records servers whose current enabled state differs from the suggested enabled set.
- If no flips, script prints no changes and exits with status 0.
- Missing `enabled` keys for flipped servers are collected in `missing_enabled` for insertion.
- Write-back avoids full YAML dump to preserve comments and key ordering.

## Concepts
- YAML config patching
- MCP server toggles
- dry-run mode

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
