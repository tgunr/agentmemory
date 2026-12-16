---
type: CommandRun
title: List email envelopes via Himalaya
description: Using himalaya CLI to fetch email metadata for 2026-09-05
resource: agentmemory://observation/obs_mto8ssgy_f5018f887ad3
tags: ["IMAP protocol", "CLI email client", "email envelope", "commandrun"]
timestamp: 2026-09-05T10:31:06.271918+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_053015
importance: 2
confidence: 1
---
# Summary

The user ran the himalaya CLI to list email envelopes for the current date. While some IMAP protocol warnings were logged, the command successfully returned a table of recent emails from Quora, cst-dev, and Atlassian.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-05
- Returned 4 email envelopes for the specified date
- IMAP warnings encountered regarding missing text and unsolicited HIGHESTMODSEQ responses
- Email IDs identified: 112051, 112050, 112049, 112045

## Concepts
- IMAP protocol
- CLI email client
- email envelope

_Importance: 2 · Confidence: 1_
