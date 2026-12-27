---
type: CommandRun
title: Himalaya email envelope list executed
description: Listed recent emails via himalaya CLI terminal command
resource: agentmemory://observation/obs_mxzq4tg9_f9faf8a42ed5
tags: ["himalaya CLI", "email envelope list", "cron job notifications", "commandrun"]
timestamp: 2026-12-23T06:00:38.169697+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list the 60 most recent email envelopes from the default account using himalaya, trimmed to the last 45 lines. The command completed successfully in 1584ms, returning a mix of system cron notifications (syncoid-runner backups) and marketing emails from December 22, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 60 with output piped to tail -45
- Duration: 1584ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211
- Tool call ID: call_8bc0227d9dbf72ee50556d97
- Output includes cron syncoid-runner jobs for datasets beta/3cl and alpha/www from root@pve
- Output includes marketing emails from LM Studio, MoreBeer!, Houston Chronicle, TurboTax, 23andMe, and others dated 2026-12-22

## Concepts
- himalaya CLI
- email envelope list
- cron job notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
