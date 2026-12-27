---
type: CommandRun
title: Himalaya Gmail envelope search for 2026-12-20
description: Terminal command retrieved email headers from Gmail account for a specific date
resource: agentmemory://observation/obs_mxxzz3ca_c0e34b7fb6ca
tags: ["email envelope search", "himalaya CLI", "Gmail integration", "commandrun"]
timestamp: 2026-12-22T01:00:34.858930+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search Gmail envelope headers for messages dated 2026-12-20. The command completed successfully in approximately one second, returning a formatted list of email metadata including sender, subject, date, and size. This likely supports an email archiving, auditing, or inbox-review workflow.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 60 "date 2026-12-20"
- Task ID: cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818
- Tool call ID: call_142152e710947d71c1b8f5b0
- Duration: 1021 ms, status: ok, no error message
- Visible message IDs range from 114800 to 114819
- Senders include davec@mac.com, Nextdoor Local News, Quora Digest, MyMiniFactory, Kilo Code, Microsoft Rewards, VoIP.ms
- Output format is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- email envelope search
- himalaya CLI
- Gmail integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
