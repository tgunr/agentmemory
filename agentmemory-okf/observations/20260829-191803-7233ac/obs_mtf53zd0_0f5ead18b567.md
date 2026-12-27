---
type: file_edit
title: Update MCP reload guidance in apply_classify.py
description: Patched a user-facing message in a Python skill script to use the Hermes Desktop /reload-mcp command.
resource: agentmemory://observation/obs_mtf53zd0_0f5ead18b567
tags: ["MCP reload", "Hermes Desktop", "Python script", "CLI output guidance", "file_edit"]
timestamp: 2026-08-30T01:37:54.367579+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The patch updates instructions printed by apply_classify.py so users are told to use the Hermes Desktop chat command /reload-mcp now after flipping server flags. This keeps the post-edit guidance aligned with the actual Hermes Desktop workflow. The change is localized to a console message and does not alter configuration logic.

## Facts
- Edited /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py in replace mode.
- Replaced the printed command "hermes mcp reload" with "/reload-mcp now   (run in Hermes Desktop chat)".
- The adjacent line still says to toggle MCP off/on in Hermes Desktop settings.
- Patch reported success and lint status ok.
- Tool warning said the file was last read with offset/limit pagination and should be re-read fully before overwriting.

## Concepts
- MCP reload
- Hermes Desktop
- Python script
- CLI output guidance

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
