---
type: decision
title: TQ server worker deadlocked; asked user whether to bounce service
description: TQ inference worker hung with --prompt-concurrency 1, blocking all generation requests
resource: agentmemory://observation/obs_mtbfxx4z_a318e8d48d3f
tags: ["deadlock troubleshooting", "launchctl unload/load restart", "prompt concurrency", "TQ inference server", "qwen3-8b-tq4", "service health verification", "decision"]
timestamp: 2026-08-27T11:30:02.574151+00:00
source: agentmemory
session_id: 20260827_061022_5a8df6
importance: 6
confidence: 1
---
# Summary

A clarify call was made because the TQ server's inference worker is deadlocked and verification requires restarting the process. Because --prompt-concurrency 1 serializes requests, one hung request wedges all inference. The user has not yet chosen between a launchctl bounce (~5s downtime) and leaving it untouched.

## Facts
- TQ server process is up, but its inference worker is deadlocked; generation requests hang forever
- Server runs with --prompt-concurrency 1, so a single stuck request blocks everything
- Proposed fix option A: bounce via launchctl unload + load (~5s downtime), service returns serving qwen3-8b-tq4, then re-run inference test to confirm
- Proposed fix option B: leave process as-is and only report it as wedged/broken
- User response was empty — no decision recorded yet

## Concepts
- deadlock troubleshooting
- launchctl unload/load restart
- prompt concurrency
- TQ inference server
- qwen3-8b-tq4
- service health verification

_Importance: 6 · Confidence: 1_
