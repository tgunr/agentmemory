---
type: CommandRun
title: Hermes memory compression verification results
description: python3 /tmp/hermes-verify-final.py showing BEFORE vs AFTER token metrics
resource: agentmemory://observation/obs_muqih69b_b5ddf93ea482
tags: ["memory compression", "token optimization", "context window management", "agent turn limits", "kanban concurrency limits", "hermes-verify-final.py", "commandrun"]
timestamp: 2026-10-02T05:17:15.116740+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 7
confidence: 1
---
# Summary

A verification script confirmed the memory compression improvements for the Hermes system, showing a 36% total token reduction across tool schemas, system prompt, and conversation state. The key multiplier fixes include lowering the compression threshold from 1.5 to 0.5, reducing max agent turns from 150 to 60, and enforcing single in-progress kanban items with faster failure limits. These changes dramatically reduce context burn over long sessions and prevent runaway tasks from wasting millions of tokens.

## Facts
- Tool schemas (deferred catalog) reduced from 22,542 to 6,763 tokens
- System prompt total reduced from 11,417 to 7,992 tokens
- Conversation unchanged at 18,952 tokens
- TOTAL memory reduced from 52,910 to 33,706 tokens (36% smaller)
- Skills injected every request: ~6,276 tokens across 187 skills
- compression.threshold changed from 1.5 to 0.5, cutting context depth per session from 850,000 to 500,000 tokens
- 20-turn context: 18.1M -> 11.1M tokens; 50-turn context: 45.1M -> 27.6M tokens
- agent.max_turns reduced from 150 to 60; runaway task worst case 3.4M -> 1.4M tokens
- kanban.max_in_progress changed from null to 1; kanban.failure_limit changed from 2 to 1
- Task t_5dcb6595 previously burned 150/150 turns twice (6.8M tokens) for nothing
- Exit code was 0 with no error output

## Concepts
- memory compression
- token optimization
- context window management
- agent turn limits
- kanban concurrency limits
- hermes-verify-final.py

## Files
- `/tmp/hermes-verify-final.py`

_Importance: 7 · Confidence: 1_
