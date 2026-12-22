---
type: CommandRun
title: Himalaya email envelope list retrieved via terminal
description: Ran himalaya envelope list for default account, page size 15
resource: agentmemory://observation/obs_mxybr1ri_239afdb46720
tags: ["himalaya CLI", "email envelope listing", "Sanoid/Syncoid monitoring", "cron syncoid-runner", "commandrun"]
timestamp: 2026-12-22T06:30:14.958113+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes using the himalaya CLI for the default account. The command completed successfully without errors, returning a formatted table of recent emails including system monitoring alerts, cron job notifications, and commercial messages. This surfaces automated ZFS replication monitoring and cron execution results relevant to system administration.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2&>1 | head -40
- Status: ok, no error, duration 1653 ms, task_id cron:4146a8cc1cca:1ea317e05cab4a87ace5f0562377fc68
- Output is a table of emails with ID, flags, subject, from, date, and size columns
- Notable messages include Sanoid/Syncoid monitoring alerts from root and cron syncoid-runner jobs for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips from davec@carltontc.com

## Concepts
- himalaya CLI
- email envelope listing
- Sanoid/Syncoid monitoring
- cron syncoid-runner

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
