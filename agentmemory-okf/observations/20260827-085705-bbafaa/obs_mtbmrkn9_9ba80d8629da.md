---
type: CommandRun
title: Pin three cron jobs to ollama-launch/qwen3:14b
description: hermes cron edit for IDs 9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941
resource: agentmemory://observation/obs_mtbmrkn9_9ba80d8629da
tags: ["cron job scheduling", "hermes CLI", "ollama-launch provider", "qwen3:14b model", "commandrun"]
timestamp: 2026-08-27T14:41:03.810871+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Ran a hermes CLI loop to repoint three cron jobs to the ollama-launch provider with qwen3:14b model. The first two edits printed schedule and skills info, but the command exited with code 255, suggesting the third pin or the subsequent warning list failed. No drift/fail/error warnings were captured in the visible output.

## Facts
- Command targeted cron IDs: 9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941
- Provider set to ollama-launch and model to qwen3:14b for each job
- First two pins printed schedule 0 3 * * *, skills none before exit code 255
- Exit code 255 indicates command failure; third pin or warning grep may have errored
- Follow-up command grep'd hermes cron list for drift/fail/error warnings

## Concepts
- cron job scheduling
- hermes CLI
- ollama-launch provider
- qwen3:14b model

_Importance: 5 · Confidence: 1_
