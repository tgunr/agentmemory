---
type: CommandRun
title: Verify compression retry recovery for session via agentmemory CLI
description: Slept 45s then ran compression --retry --limit 3, confirming 3/3 recovered
resource: agentmemory://observation/obs_mxuh0uae_ccf99099ca03
tags: ["agentmemory compression", "circuit breaker retry", "observation recovery", "CLI smoke test", "circuit_breaker_open", "commandrun"]
timestamp: 2026-12-19T13:46:45.206222+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A retry-compression verification command was run against the local agentmemory service, which reported 3 attempted, 0 failed, 3 recovered observations. The associated log entries reveal that earlier retentions were caused by circuit_breaker_open errors. This confirms the retry/recovery path of the compression pipeline is working after a circuit breaker interruption.

## Facts
- Command: sleep 45; ran node dist/cli.mjs compression --session local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b --retry --limit 3 --json from /opt/mcp/agentmemory
- Used AGENTMEMORY_URL=http://127.0.0.1:3111; timeout 400s; duration 63363ms; exit_code 0; no error
- Result: attempted=3, failed=0, recovered=3
- Items: obs_mxubnxn8_3fd22881b163 (status failed, error None, attempts 3); obs_mxubo12q_c3554488b018 (failed, None, 1); obs_mxubo99v_0840a2674262 (failed, None, 1)
- Log at /home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log showed prior warnings: "Observation retained for compression retry" with error "Error: circuit_breaker_open" for obs_mvb4p0lo_cc70d88b2e59 (session ses_ec0bd4093ffeTDL2iQb5UT0ZWB) and obs_mxg75ix3_84e442ca10f9 (session local-35e4da960e0a3d8c9e3d9289a4badb86946493f309283e84600df9a0c7854cb8)
- Command was auto-approved under a saved "always" approval (flagged as script execution via -c flag)

## Concepts
- agentmemory compression
- circuit breaker retry
- observation recovery
- CLI smoke test
- circuit_breaker_open

## Files
- `/opt/mcp/agentmemory/dist/cli.mjs`
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
