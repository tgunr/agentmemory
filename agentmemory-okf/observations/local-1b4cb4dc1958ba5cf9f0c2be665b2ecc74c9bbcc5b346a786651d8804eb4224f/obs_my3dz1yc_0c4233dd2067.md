---
type: CommandRun
title: Cron email envelope search across accounts and dates
description: Terminal command searched himalaya IMAP envelopes for default and gmail accounts on Dec 20-22, 2026
resource: agentmemory://observation/obs_my3dz1yc_0c4233dd2067
tags: ["email search", "himalaya", "IMAP envelope", "cron job", "shell command", "commandrun"]
timestamp: 2026-12-25T19:31:18.564452+00:00
source: agentmemory
session_id: local-1b4cb4dc1958ba5cf9f0c2be665b2ecc74c9bbcc5b346a786651d8804eb4224f
importance: 5
confidence: 1
---
# Summary

A cron-triggered terminal command queried email envelopes from two accounts across three days using himalaya, then filtered out marketing and automated mail to surface personal and transactional messages. The command ran successfully without errors in approximately 5.7 seconds, producing a list of envelope metadata including timestamps, sender addresses, and subjects.

## Facts
- Executed via terminal with task_id cron:4146a8cc1cca:ca2cc835d3634130a499582fa1e39739
- Searched accounts: default, gmail; dates: 2026-12-20, 2026-12-21, 2026-12-22
- Used /opt/homebrew/bin/himalaya envelope search --account $a -m INBOX -s 200 --json "date $d"
- Filtered output with grep -viE to exclude newsletters, promotions, and automated notifications
- Command completed successfully in 5726 ms with no error
- Returned envelopes showing date, sender email, and subject for relevant messages

## Concepts
- email search
- himalaya
- IMAP envelope
- cron job
- shell command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
