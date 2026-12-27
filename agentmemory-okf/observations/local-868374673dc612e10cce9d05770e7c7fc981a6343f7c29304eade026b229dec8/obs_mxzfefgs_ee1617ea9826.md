---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: Terminal command ran himalaya envelope list for gmail account, page size 25
resource: agentmemory://observation/obs_mxzfefgs_ee1617ea9826
tags: ["himalaya CLI email client", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T01:00:10.828546+00:00
source: agentmemory
session_id: local-868374673dc612e10cce9d05770e7c7fc981a6343f7c29304eade026b229dec8
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to list the most recent 25 Gmail message envelopes, truncated to 40 lines. The command completed successfully in 771 ms and returned a formatted table of email headers showing IDs, flags, subjects, senders, dates, and sizes. This provides a snapshot of recent inbox activity, including multiple "Re: Hermes Agent" threads from davec@mac.com and various newsletters and alerts.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25, piped through head -40
- Tool: terminal, task_id cron:4146a8cc1cca:190f83664cf2476ba4bb3aeccdbe5a80, tool_call_id call_efdd1eecc9e4a1ccee4c41cd
- Status: ok, duration 771 ms, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders include davec@mac.com (Re: Hermes Agent threads), Quora, Plex, Maker Forums, Ground News, Nextdoor, MyMiniFactory, Alerts in Northridge
- Several messages are flagged with asterisk (*) in the FLAGS column

## Concepts
- himalaya CLI email client
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
