---
type: file_write
title: Script estimates tool-schema token cost and turn-runway impact
description: Diagnostic helper written to quantify token burn from repeated agent turns and config-inherited overhead
resource: agentmemory://observation/obs_muqicojw_e967bf11c4a3
tags: ["token cost estimation", "agent max turns runaway", "tool schema overhead", "Hermes config.yaml", "per-task runtime limits", "file_write"]
timestamp: 2026-10-02T05:13:45.545468+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

A diagnostic script was written to estimate how much token cost accrues per request from tool schemas and how that scales with the 150-turn limit, using session request dumps from ~/.hermes. The analysis argues that repeated runaway turns on a few tasks, not normal usage, drive most of the cost, and that global agent.max_turns is the key multiplier while runtime limits and skills should be tuned per task. It supports decision-making about tightening per-task limits rather than globally cutting turns.

## Facts
- Script created at /tmp/hermes-verify-kanbancost.py (resolved to /private/tmp/hermes-verify-kanbancost.py), 1445 bytes, lint status ok, verified.
- Reads ~/.hermes/sessions/request_dump_*.json files, excludes ones with _cron_ in the basename, sorts by mtime descending, and inspects the top 40.
- Estimates token count as len(string)/3.6 and computes average per-request tool-schema cost from dumped request bodies.
- Models worst-case cost for max_turns of 150 (current), 60 (trimmed), and 40 (strict) by multiplying turns by per-request schema cost.
- Notes task t_5dcb6595 burned 150/150 turns twice, implying 300 total turns on a task that never finished; 3-day insights input totaled 28.9M tokens, suggesting a few runaway tasks dominate the bill.
- States workers inherit from config.yaml, not per-task: full system prompt ~11,400 tok plus tool schemas every turn, agent.max_turns = 150, and all enabled MCP servers.
- Lists per-task trimmable knobs: max_runtime_seconds (hard wall with SIGTERM and requeue), goal_mode/goal_max_turns, and skills pinning to shrink the prompt.

## Concepts
- token cost estimation
- agent max turns runaway
- tool schema overhead
- Hermes config.yaml
- per-task runtime limits

## Files
- `/tmp/hermes-verify-kanbancost.py`
- `/private/tmp/hermes-verify-kanbancost.py`

_Importance: 6 · Confidence: 1_
