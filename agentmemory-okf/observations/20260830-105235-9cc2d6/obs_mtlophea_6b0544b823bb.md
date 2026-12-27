---
type: CommandRun
title: Test of hermes --resume latest continuation
description: Ran hermes chat --resume latest with oneshot query "CONTINUED"
resource: agentmemory://observation/obs_mtlophea_6b0544b823bb
tags: ["hermes CLI resume", "session continuation", "oneshot mode", "commandrun"]
timestamp: 2026-09-03T15:33:07.278916+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The test invoked hermes with --resume latest and a oneshot query expecting "CONTINUED". It resumed the prior session 20260903_102659_ff86f3 but the captured output only showed session metadata and resume hints, not the requested reply, so continuation behavior is not clearly confirmed from this run.

## Facts
- Command: timeout 20 hermes chat --resume latest --query "Reply with exactly: CONTINUED" --provider kilocode --model kilo-auto/frontier --oneshot
- Resumed session id 20260903_102659_ff86f3 titled "Reply with pong"
- Session duration 6s, 4 messages (2 user, 0 tool calls)
- Exit code 0; no "CONTINUED" reply visible in tail output
- Output printed resume hint lines instead of model response

## Concepts
- hermes CLI resume
- session continuation
- oneshot mode

## Files
- `/private/tmp`

_Importance: 4 · Confidence: 1_
