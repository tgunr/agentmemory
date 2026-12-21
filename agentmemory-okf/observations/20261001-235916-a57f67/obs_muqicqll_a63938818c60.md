---
type: CommandRun
title: Measured kanban agent token cost and runaway max_turns
description: Verification script shows 150 turns can cause millions of wasted tokens per task
resource: agentmemory://observation/obs_muqicqll_a63938818c60
tags: ["LLM token cost", "agent max_turns", "prompt schema overhead", "per-task runtime limits", "MCP servers", "skills pruning", "commandrun"]
timestamp: 2026-10-02T05:13:48.199142+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 8
confidence: 1
---
# Summary

A terminal verification run measured kanban agent token costs and showed that high max_turns settings create huge worst-case token usage. One unfinished task consumed 6.8M tokens by burning 150 turns twice, and a few runaway tasks dominate the three-day 28.9M token input total. The key mitigation is to trim per-task runtime and goal limits and pin only needed skills, while keeping global config changes limited.

## Facts
- Verification script /tmp/hermes-verify-kanbancost.py completed with exit code 0.
- Measured schema cost was 22,542 tokens per request, and the full system prompt was about 11,400 tokens.
- Worst-case token estimates per task run were 3.4M with max_turns=150, 1.4M with max_turns=60, and 0.9M with max_turns=40.
- Task t_5dcb6595 burned 150/150 turns twice, costing 6.8M tokens for one task that never finished.
- Three-day insights total input was 28.9M tokens, and a few runaway tasks accounted for most of the bill.
- Workers inherit config.yaml values rather than per-task settings: full system prompt plus 22,542 tokens of schemas every turn, agent.max_turns=150 as the runaway multiplier, and all enabled MCP servers.
- Per-task settings to trim on the card, not globally: max_runtime_seconds as a hard wall with SIGTERM and requeue, goal_mode/goal_max_turns, and skills pinned only as needed to shrink the prompt.

## Concepts
- LLM token cost
- agent max_turns
- prompt schema overhead
- per-task runtime limits
- MCP servers
- skills pruning

## Files
- `/tmp/hermes-verify-kanbancost.py`

_Importance: 8 · Confidence: 1_
