---
type: file_edit
title: Updated trigger section in TQ serve debug skill
description: Replaced vague trigger description with specific failure symptoms for TurboQuant model hangs and API errors
resource: agentmemory://observation/obs_mtbdxg0g_4101cce116de
tags: ["documentation update", "TurboQuant MLX model debugging", "API endpoint health monitoring", "file_edit"]
timestamp: 2026-08-27T10:33:41.193574+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

A patch tool replaced the Trigger section of the TurboQuant serve-debug skill markdown file. The previous vague reference to "When to Use" was replaced with concrete diagnostic symptoms: model commands hanging forever, chat completions returning 500 or timing out while health endpoints remain alive, and user-reported non-responsiveness. This makes the skill easier to trigger correctly when debugging TurboQuant MLX serving issues.

## Facts
- File edited: /Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md
- Old trigger text: Same as "When to Use" above — load this skill the moment a TQ local model switch fails to produce output.
- New trigger text includes /tq8, /tq14, /tq27 hangs forever after model switch, POST /v1/chat/completions returns 500 or times out while /health and /v1/models still respond, and user reports of TurboQuant model not responding
- Applies to all sizes: 8B, 14B, 27B; worked example uses 14B
- Patch succeeded; lint skipped for .md files

## Concepts
- documentation update
- TurboQuant MLX model debugging
- API endpoint health monitoring

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`

_Importance: 4 · Confidence: 1_
