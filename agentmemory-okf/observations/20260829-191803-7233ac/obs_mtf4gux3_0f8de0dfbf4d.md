---
type: FileRead
title: Read tail of apply_classify.py
description: Final apply logic and CLI argument handling
resource: agentmemory://observation/obs_mtf4gux3_0f8de0dfbf4d
tags: ["CLI argument parsing", "dry-run default", "MCP server toggle", "fileread"]
timestamp: 2026-08-30T01:19:55.522072+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 2
confidence: 1
---
# Summary

The inspected section completes the apply function and defines the command-line interface. It shows that config changes are only written when flags actually change, otherwise the script exits without modifying config.yaml. The CLI defaults to a dry run and requires --apply to persist changes.

## Facts
- File path is /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
- Read lines 137-170 of a 170-line, 6765-byte file
- If changed is 0, the script prints that no enabled lines needed flipping or inserting and returns 0 without writing
- If changed is nonzero, it writes CONFIG_PATH and prints the number of flipped server flags
- The script prints instructions to reload MCP after writing config
- CLI supports --enable with zero or more server names, --dry-run, and --apply
- Dry run is true by default unless --apply is passed

## Concepts
- CLI argument parsing
- dry-run default
- MCP server toggle

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 2 · Confidence: 1_
