---
type: file_edit
title: Updated /optimize skill documentation options
description: SKILL.md patch clarifying --apply and --apply-last behavior
resource: agentmemory://observation/obs_mtoiuz87_3990c821ac1e
tags: ["skill documentation", "MCP flags", "gateway restart", "apply_classify.py", "file_edit"]
timestamp: 2026-09-05T15:12:44.499998+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A patch updated the Options section of the autonomous-ai-agents optimize skill docs. The --apply flag description was expanded to include writing the model, restarting the gateway, and printing the prompt, replacing the older print /model command behavior. The --apply-last flag description was also detailed to include switching model, restarting gateway, and echoing the saved prompt after re-running apply_classify.py against the live config.

## Facts
- Modified /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md
- --apply now: classify + write MCP flags + write model + restart gateway + print prompt (was: print /model command)
- --apply-last now: re-runs apply_classify.py against live config.yaml, switches model, restarts gateway, echoes saved prompt
- Patch applied successfully, lint skipped for .md files

## Concepts
- skill documentation
- MCP flags
- gateway restart
- apply_classify.py

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
