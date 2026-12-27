---
type: file_edit
title: Pass saved prompt through when re-applying suggestion in optimize.py
description: Two apply() call sites updated to forward last.get("prompt")
resource: agentmemory://observation/obs_mtlox9by_5e2112c89de7
tags: ["CLI re-apply flow", "saved suggestion persistence", "prompt forwarding", "file_edit"]
timestamp: 2026-09-03T15:39:10.076609+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Two apply() invocations in optimize.py were updated to pass the saved prompt (last.get("prompt", "")) as a keyword argument. Previously the re-apply paths dropped the prompt, so re-applying a saved suggestion could lose the original prompt context. The change ensures consistency with the apply() signature's prompt parameter.

## Facts
- File edited: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
- In --apply-last branch: apply() now receives prompt=last.get("prompt", "")
- In --apply with no prompt branch: apply() now receives prompt=last.get("prompt", "")
- Both changes ensure the saved prompt is forwarded when re-applying a saved suggestion
- Patch applied successfully; lint status ok

## Concepts
- CLI re-apply flow
- saved suggestion persistence
- prompt forwarding

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
