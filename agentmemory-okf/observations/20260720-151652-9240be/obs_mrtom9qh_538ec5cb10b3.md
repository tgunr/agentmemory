---
type: CommandRun
title: route_raw.py returns invalid model ID error
description: Executed python3 /tmp/route_raw.py; API rejected qwen3:latest with code 400
resource: agentmemory://observation/obs_mrtom9qh_538ec5cb10b3
tags: ["LLM model routing", "invalid model ID", "API error handling", "commandrun"]
timestamp: 2026-07-20T20:33:22.118652+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The terminal ran python3 /tmp/route_raw.py and received a JSON error stating that qwen3:latest is not a valid model ID with code 400. The command itself succeeded (exit 0), but the underlying routing request failed because the specified model is not recognized by the backend.

## Facts
- Command: python3 /tmp/route_raw.py
- Exit code: 0, no shell error
- Response error: qwen3:latest is not a valid model ID, code 400
- Response user_id: org_2uwFc1szZKyZweUX7pX97kXQf2O

## Concepts
- LLM model routing
- invalid model ID
- API error handling

## Files
- `/tmp/route_raw.py`

_Importance: 4 · Confidence: 1_
