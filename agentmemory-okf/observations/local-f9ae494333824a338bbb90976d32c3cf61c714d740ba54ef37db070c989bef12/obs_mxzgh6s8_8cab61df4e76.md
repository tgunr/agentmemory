---
type: CommandRun
title: List emails via himalaya CLI
description: terminal command listing envelopes from default account
resource: agentmemory://observation/obs_mxzgh6s8_8cab61df4e76
tags: ["himalaya CLI", "email envelope listing", "terminal command execution", "syncoid-runner cron job", "commandrun"]
timestamp: 2026-12-23T01:30:19.160295+00:00
source: agentmemory
session_id: local-f9ae494333824a338bbb90976d32c3cf61c714d740ba54ef37db070c989bef12
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to list email envelopes from the default account, returning approximately 30 messages dated December 22, 2026. The list includes commercial newsletters, marketing emails, and a cron job notification for syncoid-runner on dataset alpha/www. The command completed successfully in 1954ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40
- Status: ok, duration 1954 ms, no error
- Output shows ~30 emails dated 2026-12-22 with message IDs 370001 down to 369983
- Senders include LM Studio, MoreBeer!, TurboTax, 23andMe, Houston Chronicle, ROCKLER, and others
- One cron notification from root@pve running /usr/local/bin/syncoid-runner --cleanup --dataset alpha/www
- Email sizes range from ~10 KiB to ~126 KiB

## Concepts
- himalaya CLI
- email envelope listing
- terminal command execution
- syncoid-runner cron job

## Files
- `/opt/homebrew/bin/himalaya`
- `/usr/local/bin/syncoid-runner`

_Importance: 3 · Confidence: 1_
