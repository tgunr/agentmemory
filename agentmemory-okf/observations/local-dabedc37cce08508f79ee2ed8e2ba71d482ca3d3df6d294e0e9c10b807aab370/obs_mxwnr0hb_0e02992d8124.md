---
type: CommandRun
title: Himalaya email envelope search for 2026-12-20 across two accounts
description: Terminal command via himalaya CLI searching email envelopes by date
resource: agentmemory://observation/obs_mxwnr0hb_0e02992d8124
tags: ["himalaya email CLI", "envelope search", "email archiving", "commandrun"]
timestamp: 2026-12-21T02:30:36.335202+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search envelope headers for messages dated 2026-12-20 across two accounts (default and gmail). The command succeeded in 2056ms and returned a formatted table of email metadata including IDs, subjects, senders, dates, and sizes. Output was truncated but shows multiple marketing and notification emails from the default account before the Gmail section header.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default date 2026-12-20 and --account gmail date 2026-12-20, piped through sed -n '1,40p'
- Duration: 2056ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:fd2ecefc69df499381ac0ac32541e95d
- Output shows default account emails dated 2026-12-20 including IDs 369792-369807 with subjects from senders like ACME DOLL, Product Hunt Daily, CL Search Alerts, Military Star, U.S. Department of Veterans Affairs, AAA Northeast, Anova Culinary, Bill O'Reilly, Klarna, GoDaddy Renewals
- Output truncated after "=== GMAIL ===" separator; Gmail account results not fully visible
- Email metadata columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- himalaya email CLI
- envelope search
- email archiving

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
