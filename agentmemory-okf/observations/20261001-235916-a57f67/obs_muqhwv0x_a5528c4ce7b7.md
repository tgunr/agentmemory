---
type: CommandRun
title: Token usage breakdown across 60 real captured requests
description: python3 /tmp/hermes-verify-real.py analyzed average per-request token distribution
resource: agentmemory://observation/obs_muqhwv0x_a5528c4ce7b7
tags: ["token budget analysis", "tool schema overhead", "prompt optimization", "commandrun"]
timestamp: 2026-10-02T05:01:27.439493+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 6
confidence: 1
---
# Summary

A verification script averaged 60 real captured requests and found tool schemas dominate per-request cost at ~18,089 of ~38,071 tokens, a fixed overhead on every request. With 66 distinct tools in flight, tool_search alone accounts for 3,122 tokens, indicating significant optimization potential in schema reduction.

## Facts
- Averaged 60 real captured requests
- Total ~38,071 tokens per request
- System prompt ~9,966 tokens
- Tool schemas ~18,089 tokens, fixed cost on every request (largest single category)
- User messages ~991 tokens
- Assistant + tool ~2,658 tokens
- Other roles ~6,367 tokens
- 66 distinct tools in flight
- Largest tool schemas: tool_search 3,122, delegate_task 1,354, terminal 1,178, skill_manage 1,035, browser_exec 1,006

## Concepts
- token budget analysis
- tool schema overhead
- prompt optimization

## Files
- `/tmp/hermes-verify-real.py`

_Importance: 6 · Confidence: 1_
