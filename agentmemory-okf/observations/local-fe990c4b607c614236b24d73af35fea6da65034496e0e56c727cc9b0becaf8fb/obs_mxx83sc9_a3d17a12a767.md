---
type: CommandRun
title: Himalaya envelope search for emails after 2026-12-19
description: Terminal command via himalaya CLI listing recent emails
resource: agentmemory://observation/obs_mxx83sc9_a3d17a12a767
tags: ["himalaya CLI", "email envelope search", "terminal command", "commandrun"]
timestamp: 2026-12-21T12:00:24.633951+00:00
source: agentmemory
session_id: local-fe990c4b607c614236b24d73af35fea6da65034496e0e56c727cc9b0becaf8fb
importance: 3
confidence: 1
---
# Summary

A terminal command searched the default himalaya email account for envelopes after 2026-12-19, limiting results to 50 and piping through tail. The command completed successfully in 1699 ms and returned a table of recent emails from December 20, 2026, including retail promotions, a VA appointment notice, and TSA PreCheck enrollment information.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -s 50 "after 2026-12-19" 2>&1 | tail -60
- Execution duration: 1699 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:c3936552072949168dbd0976a971ad1f
- Search returned emails dated 2026-12-20 from senders including ACME DOLL, Product Hunt, U.S. Department of Veterans Affairs, AAA Northeast, Klarna, GoDaddy
- Output truncated after displaying approximately 14 email rows with ID, subject, from, date, and size columns

## Concepts
- himalaya CLI
- email envelope search
- terminal command

_Importance: 3 · Confidence: 1_
