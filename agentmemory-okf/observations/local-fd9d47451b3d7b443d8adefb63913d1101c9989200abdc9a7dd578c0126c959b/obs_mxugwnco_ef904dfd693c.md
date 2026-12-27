---
type: CommandRun
title: Agent memory compression failed due to invalid OpenAI token
description: post_tool_call hook for compression CLI on session local-fd9d4745...
resource: agentmemory://observation/obs_mxugwnco_ef904dfd693c
tags: ["agentmemory compression", "OpenAI API authentication error", "INVALID_TOKEN", "compression retry", "commandrun"]
timestamp: 2026-12-19T13:43:29.592141+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 6
confidence: 1
---
# Summary

A post_tool_call hook recorded the result of an agentmemory compression command (sleep 45s then CLI with --retry --limit 2 --json) for session local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b. One observation, obs_mxubnxn8_3fd22881b163, failed compression due to an OpenAI 401 INVALID_TOKEN authentication error, leaving zero recovered. Logs confirm two observations were retained for retry across two different sessions.

## Facts
- Compression CLI reported attempted=1, failed=1, recovered=0 with --retry --limit 2 --json
- Observation obs_mxubnxn8_3fd22881b163 failed compression with status compression_failed
- Root cause: OpenAI API 401 INVALID_TOKEN / authentication_required ("Your authentication token is invalid. Please sign in again.")
- Logs show two observations retained for compression retry, including obs_muwfx5dt_a735455f392b (session 20261006_033134_c51687)
- Log file pattern: /home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log

## Concepts
- agentmemory compression
- OpenAI API authentication error
- INVALID_TOKEN
- compression retry

## Files
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`

_Importance: 6 · Confidence: 1_
