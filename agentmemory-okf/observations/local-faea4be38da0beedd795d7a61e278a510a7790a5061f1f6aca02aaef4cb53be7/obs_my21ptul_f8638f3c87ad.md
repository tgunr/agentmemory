---
type: CommandRun
title: Himalaya Gmail envelope list filtered by date
description: Cron task retrieved Gmail message headers for 2026-12-23, page 2
resource: agentmemory://observation/obs_my21ptul_f8638f3c87ad
tags: ["himalaya email CLI", "envelope list", "Gmail account integration", "cron scheduled task", "correo electrónico CLI", "commandrun"]
timestamp: 2026-12-24T21:00:26.589510+00:00
source: agentmemory
session_id: local-faea4be38da0beedd795d7a61e278a510a7790a5061f1f6aca02aaef4cb53be7
importance: 4
confidence: 1
---
# Summary

A terminal command listed Gmail email envelopes via the himalaya CLI, paging through page 2 with 60 results and filtering for messages dated December 23, 2026. The command completed successfully, returning roughly 15 message headers including threads from davec@mac.com and newsletters from Internxt, Harvey Tools, Quora, TurnKey, and Ground News. This appears to be part of a recurring cron-based email processing workflow.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 --page 2, filtered with grep -E '2026-12-23' and head -60
- Tool: terminal, duration 1482 ms, exit_code 0, status ok, no error
- Task ID: cron:4146a8cc1cca:6416ece108fb4b2e9437954826652045
- Returned ~15 email envelopes dated 2026-12-23 with IDs, subjects, senders, timestamps, and sizes
- Senders include davec@mac.com (multiple "Re: Hermes Agent"), Internxt, Harvey Tools, Quora Digest, TurnKey GNU/Linux, Ground News

## Concepts
- himalaya email CLI
- envelope list
- Gmail account integration
- cron scheduled task
- correo electrónico CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
