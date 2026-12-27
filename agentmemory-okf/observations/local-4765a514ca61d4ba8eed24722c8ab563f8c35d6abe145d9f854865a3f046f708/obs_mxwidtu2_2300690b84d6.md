---
type: CommandRun
title: Himalaya email envelope list command executed
description: Listed recent emails via terminal, including cron backup notifications
resource: agentmemory://observation/obs_mxwidtu2_2300690b84d6
tags: ["himalaya email client", "terminal command execution", "cron job notifications", "syncoid-runner ZFS backup", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T00:00:23.114421+00:00
source: agentmemory
session_id: local-4765a514ca61d4ba8eed24722c8ab563f8c35d6abe145d9f854865a3f046f708
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list email envelopes for the default account, returning a table of recent messages. The list contains automated cron job notifications from syncoid-runner managing ZFS datasets alongside standard personal and marketing emails. The command completed successfully in 1363ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 50 2&>1 | tail -60
- Tool: terminal, duration: 1363ms, status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:508608e10dde40638b524ef6505b1b36
- Output includes cron emails from syncoid-runner for datasets alpha/documentation, beta/zips, beta/3cl, alpha/www
- Output includes personal emails from senders such as PwnCNC, IMDb, ROCKLER, USAA, Kickstarter, and Product Hunt

## Concepts
- himalaya email client
- terminal command execution
- cron job notifications
- syncoid-runner ZFS backup
- email envelope listing

_Importance: 3 · Confidence: 1_
