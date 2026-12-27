---
type: CommandRun
title: List Gmail INBOX emails via himalaya CLI
description: Terminal command listing 30 recent Gmail INBOX message envelopes
resource: agentmemory://observation/obs_mxzvhhr5_3a0a5852c6f8
tags: ["himalaya email CLI", "Gmail IMAP envelope listing", "email client terminal integration", "commandrun"]
timestamp: 2026-12-23T08:30:27.617713+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya email CLI to list envelopes from the Gmail INBOX, limiting output to 30 messages. The command completed successfully in 971ms, returning a formatted table of recent emails including security alerts, news digests, and ongoing Hermes Agent conversation threads.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 30
- Tool: terminal, task_id: cron:4146a8cc1cca:6f68a8f2bc234c149e0a4f5e5853cdd6
- Status: ok, duration_ms: 971, no error
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Notable senders: Quora Digest, davec@mac.com (Hermes Agent threads), TurnKey GNU/Linux, Ground News, Plex
- Some messages flagged with *, dates range from 2026-12-22 to 2026-12-23

## Concepts
- himalaya email CLI
- Gmail IMAP envelope listing
- email client terminal integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
