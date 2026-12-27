---
type: CommandRun
title: AgentMemory compression retry failures and health metrics
description: Diagnostic command inspected logs and /agentmemory/health over a 120-second window
resource: agentmemory://observation/obs_mxuwujmh_0f7470dda5b1
tags: ["agentmemory compression retry", "OpenAI max_tokens", "mem::compress", "OPENAI_REASONING_EFFORT", "commandrun"]
timestamp: 2026-12-19T21:09:45.305319+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

A shell command checked the newest agentmemory log for compression retry warnings and polled the /agentmemory/health endpoint before and after a 120-second sleep. The logs show three observations stuck in retry because OpenAI responses hit max_tokens before any content. Health metrics reveal mem::compress has far more failures than successes (~69k vs ~45k), with both counters ticking up during the observation window, indicating the compression pipeline is actively failing at scale.

## Facts
- Three observations retained for compression retry due to OpenAI max_tokens (1024) errors: obs_mu5ff97w_70185fdfb608, obs_mxuwqyqu_ae097d3ce906, obs_mxubpp2a_7d3086da0352
- Error message: "OpenAI response hit max_tokens (1024) before any content. Raise MAX_TOKENS or lower OPENAI_REASONING_EFFORT."
- Health metrics at t0: mem::compress (45752 success, 69128 failure), mem::summarize (10204 success, 45198 failure)
- Health metrics at t120: mem::compress (45757 success, 69132 failure), mem::summarize (10204 success, 45198 failure)
- mem::compress failures increased by 4 and successes by 5 over 120 seconds; mem::summarize stayed flat
- Log path: /home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log
- Secret sourced from /home/davec/.agentmemory/.env (value stripped)
- Command duration 120973 ms, status ok, exit code 0

## Concepts
- agentmemory compression retry
- OpenAI max_tokens
- mem::compress
- OPENAI_REASONING_EFFORT

## Files
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`
- `/home/davec/.agentmemory/.env`

_Importance: 6 · Confidence: 1_
