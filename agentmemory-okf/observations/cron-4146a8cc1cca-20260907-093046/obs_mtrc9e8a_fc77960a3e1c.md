---
type: CommandRun
title: Himalaya envelope list returns empty INBOX result
description: Terminal command listing emails after 2026-09-07
resource: agentmemory://observation/obs_mtrc9e8a_fc77960a3e1c
tags: ["IMAP", "himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-09-07T14:31:18.342822+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_093046
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya CLI to list email envelopes from INBOX dated after 2026-09-07. The command succeeded but returned zero matching messages. IMAP protocol warnings appeared in stderr but did not affect the exit code.

## Facts
- Command: himalaya envelope list -f INBOX -s 50 "after 2026-09-07" 2&gt;1 | head -80
- Exit code: 0, error: null
- Result table contains only headers (ID, FLAGS, SUBJECT, FROM, DATE) with no data rows
- IMAP warnings: missing UNSEEN OK untagged response, rectified missing text, unsolicited Status HIGHESTMODSEQ 15410586

## Concepts
- IMAP
- himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
