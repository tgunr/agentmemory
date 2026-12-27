---
type: CommandRun
title: himalaya envelope search in INBOX after 2026-12-22
description: Terminal command listing recent email headers via himalaya CLI
resource: agentmemory://observation/obs_my1hcnfq_b41fec78078d
tags: ["himalaya email CLI", "IMAP envelope search", "cron email monitoring", "commandrun"]
timestamp: 2026-12-24T11:30:19.430786+00:00
source: agentmemory
session_id: local-13bfc11f9eec750229641c763b53ba7df89ffe4e50c41fb176c44efda7e4619a
importance: 5
confidence: 1
---
# Summary

A himalaya CLI command searched the default account's INBOX for envelopes after 2026-12-22 ordered by date descending. The command succeeded and returned a formatted table of recent email headers, useful for reviewing inbox activity and identifying automated cron messages, security alerts, and marketing emails.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope search --account default -m INBOX -s 100 "after 2026-12-22 order by date desc"
- Status: ok, no error, duration 1658ms, task_id cron:4146a8cc1cca:9d32114249e249b5a4a6ab4329a6249c
- Output is a table of email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails dated 2026-12-22 to 2026-12-23, including Smithery security notice, Klarna, syncoid cron alerts, Polymaker, USAA, Fidelity, Harbor Freight
- Notable senders include davec@carltontc.com, root@pve, Smithery Security Team, The 713 Evening | Houston Chronicle

## Concepts
- himalaya email CLI
- IMAP envelope search
- cron email monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
