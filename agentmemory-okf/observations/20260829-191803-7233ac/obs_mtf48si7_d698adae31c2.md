---
type: FileRead
title: Read apply_classify.py config rewrite logic (lines 82-136)
description: MCP server enabled-flag flipping without destroying YAML comments
resource: agentmemory://observation/obs_mtf48si7_d698adae31c2
tags: ["MCP server classification", "YAML surgical edit preserving comments", "config.yaml enabled flag", "fileread"]
timestamp: 2026-08-30T01:13:39.146553+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Lines 82-136 implement the surgical config rewrite that flips enabled flags for classified MCP servers. It avoids a full yaml.safe_dump to preserve comments and key order, tracks current server/indent state, and inserts missing enabled keys for servers that default to enabled.

## Facts
- File: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py (170 lines total)
- Code writes back to CONFIG_PATH preserving structure and comments by editing only `enabled:` lines inside the `mcp_servers:` block
- Servers missing an `enabled:` key but present in flips_by_name are collected into missing_enabled set; they default to ON when absent
- Missing `enabled:` keys are inserted immediately after the server header line with correct indentation
- Existing `enabled:` lines are replaced with "true"/"false" based on membership in enabled_set
- Block boundaries detected by top-level keys with no leading whitespace; server headers matched by regex `^  [A-Za-z0-9_-]+:\s*$`

## Concepts
- MCP server classification
- YAML surgical edit preserving comments
- config.yaml enabled flag

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
