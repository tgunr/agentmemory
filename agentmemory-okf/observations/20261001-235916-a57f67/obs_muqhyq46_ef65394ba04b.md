---
type: CommandRun
title: Run token savings analysis script
description: Analysis of prompt overhead and potential reduction levers
resource: agentmemory://observation/obs_muqhyq46_ef65394ba04b
tags: ["token optimization", "MCP servers", "prompt engineering", "context window management", "tool schemas", "commandrun"]
timestamp: 2026-10-02T05:02:54.387795+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

The script /tmp/hermes-verify-savings.py was executed to quantify token usage in requests. The results identify specific areas for optimization, primarily by disabling unused MCP servers and toolsets to reduce schema bloat.

## Facts
- Current average request size is 52,910 tokens.
- Fixed overhead (tool schemas + system prompt) constitutes 64.2% of the total request.
- Largest individual saving lever is disabling unused toolsets (e.g., cronjob, delegation, kanban) for ~6,687 tokens.
- Trimming MCP servers and shrinking the skill set can save ~5,706 tokens combined.
- Estimated total saving is 13,444 tokens, reducing request size by 25% to 39,466 tokens.

## Concepts
- token optimization
- MCP servers
- prompt engineering
- context window management
- tool schemas

## Files
- `/tmp/hermes-verify-savings.py`

_Importance: 6 · Confidence: 1_
