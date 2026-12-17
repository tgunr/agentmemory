---
type: CommandRun
title: List email envelopes with Himalaya
description: Querying IMAP messages for 2026-09-06
resource: agentmemory://observation/obs_mtq13egl_5c057b91ed7a
tags: ["IMAP", "CLI", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-06T16:30:56.751904+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_113006
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output provides a table of recent emails, including critical security-related notifications from Google and GitHub.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-06
- The command returned 9 email messages from the specified date.
- IMAP warnings occurred regarding missing 'text' in response and unsolicited HIGHESTMODSEQ status.
- Relevant subjects include security alerts from Google and a GitHub PAT leak notification.

## Concepts
- IMAP
- CLI
- email envelope
- himalaya

_Importance: 3 · Confidence: 1_
