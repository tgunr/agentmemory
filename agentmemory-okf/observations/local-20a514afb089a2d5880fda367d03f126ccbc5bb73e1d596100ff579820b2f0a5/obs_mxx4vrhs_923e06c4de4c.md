---
type: CommandRun
title: himalaya envelope list executed via terminal
description: Listed 30 email envelopes from default account using himalaya CLI
resource: agentmemory://observation/obs_mxx4vrhs_923e06c4de4c
tags: ["himalaya email CLI", "email envelope listing", "cron monitoring", "syncoid ZFS backup notifications", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T10:30:11.440920+00:00
source: agentmemory
session_id: local-20a514afb089a2d5880fda367d03f126ccbc5bb73e1d596100ff579820b2f0a5
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to list envelopes from the default account with a page size of 30. The command completed successfully in 1636 ms and returned a table of recent emails, including automated ZFS replication cron notifications from syncoid-runner and various personal/marketing messages. This observation captures raw email envelope metadata for the default mail account.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 2>&1
- Status: ok, duration 1636 ms, no error
- Tool call ID: call_bd773cf6a7c13eb452e990cd
- Task ID: cron:4146a8cc1cca:7af9e565901e4626841afb3f3c676e37
- Output table shows columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple cron syncoid-runner emails from davec@carltontc.com dated 2026-12-20 and 2026-12-21
- Other senders include Robinhood, MuseHub, Ollama, root, Harbor Freight, Northridge Recommendation Posts, Green Tractor Talk

## Concepts
- himalaya email CLI
- email envelope listing
- cron monitoring
- syncoid ZFS backup notifications
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
