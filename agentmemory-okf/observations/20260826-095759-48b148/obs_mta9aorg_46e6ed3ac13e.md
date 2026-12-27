---
type: Error
title: Patch failed: old_string not found in SKILL.md
description: Attempt to append gateway-kickstart wedge note to turboquant-mlx-serving skill doc
resource: agentmemory://observation/obs_mta9aorg_46e6ed3ac13e
tags: ["patch mismatch", "turboquant serving", "mlx server wedge", "error"]
timestamp: 2026-08-26T15:36:14.808252+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

A patch attempt to extend SKILL.md with a note about gateway `kickstart -k` wedging the single-threaded mlx serve (process alive, /v1/models 200 but chat/completions hangs; fix is kill wedged PID then launchctl load) failed because the target substring did not match the file content. The intended change was not applied.

## Facts
- File: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
- Mode: replace; old_string ended with "When testing a newly served reasoning model, use a large `max_tokens` so the thinking can finish."
- Patch returned success: false — "Could not find a match for old_string in the file"
- Suggested sections included lines around 254-296 (provider models dict and ollama orphan diagnosis)

## Concepts
- patch mismatch
- turboquant serving
- mlx server wedge

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 3 · Confidence: 1_
