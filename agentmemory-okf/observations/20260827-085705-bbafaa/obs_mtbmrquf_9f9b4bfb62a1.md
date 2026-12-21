---
type: CommandRun
title: Edited hermes cron job df2ba22a5941
description: Set provider to ollama-launch and model to qwen3:14b
resource: agentmemory://observation/obs_mtbmrquf_9f9b4bfb62a1
tags: ["hermes cron", "ollama-launch", "qwen3:14b", "scheduled task configuration", "commandrun"]
timestamp: 2026-08-27T14:41:11.844936+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A hermes cron job (df2ba22a5941) was edited to use the ollama-launch provider with the qwen3:14b model. The resulting job, named nightly-okf-index, runs on a daily schedule at 3:17 AM and is associated with the kilo-agentmemory-integration skill. The edit completed successfully.

## Facts
- Command: hermes cron edit df2ba22a5941 --provider ollama-launch --model qwen3:14b
- Cron job name: nightly-okf-index
- Schedule: 17 3 * * * (daily at 3:17 AM)
- Skills: kilo-agentmemory-integration
- Exit code: 0, no error

## Concepts
- hermes cron
- ollama-launch
- qwen3:14b
- scheduled task configuration

_Importance: 5 · Confidence: 1_
