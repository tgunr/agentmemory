---
type: FileRead
title: Read classify SKILL.md MCP pruning procedure
description: Lines 30-64 of the autonomous AI agents classify skill
resource: agentmemory://observation/obs_muqme8fm_27b968f4ba53
tags: ["MCP token optimization", "classifier skill workflow", "MCP server toggles", "dry-run apply", "on-device classifier", "Hermes skills", "fileread"]
timestamp: 2026-10-02T07:06:56.432574+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 2
confidence: 1
---
# Summary

The read documents a workflow for pruning MCP servers to reduce token overhead by classifying the user request and suggesting a server set. It specifies that /classify saves results for /apply, that applying requires explicit confirmation, and that script changes need a dry-run followed by apply before toggling MCP off and on. The guidance matters because it prevents unintended MCP changes and avoids an ineffective reload command.

## Facts
- Read /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md lines 30-64 of 121; output was truncated and offset 65 is needed to continue.
- The skill covers reducing MCP token overhead, trimming MCP servers, and enabling only needed servers.
- The procedure uses /classify arguments if provided, otherwise the last user message, and runs python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py with the prompt quoted as an argument to avoid shell interpolation.
- classify.py prints the classified label, confidence, and suggested server set; if fm_router is missing it errors and the user must be told Kilo must be installed for the on-device classifier.
- classify.py also saves the prompt and servers to get_hermes_home()/.optimize_last.json, the same store used by /optimize; for MCP-only work model_actionable is false, so /apply will not switch models.
- The accept path is /apply after previewing with /apply-show; do not run the apply script unless the user typed /apply or gave an explicit yes. /apply runs optimize.py --apply-last for MCP toggles only, no or ignore leaves servers unchanged, and modify asks which servers before running apply_classify.py --enable ... --apply.
- For the modify path, dry-run first with python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py --enable apple-mcp iMCP --dry-run, then run the same command with --apply; after writing, tell the user to toggle MCP off/on in settings using /reload-mcp now in chat.
- Do not run hermes mcp reload because it is a no-op on this install.

## Concepts
- MCP token optimization
- classifier skill workflow
- MCP server toggles
- dry-run apply
- on-device classifier
- Hermes skills

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 2 · Confidence: 1_
