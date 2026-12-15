---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail envelopes for the default account
resource: agentmemory://observation/obs_mtun6vjk_e0f05717aa92
tags: ["IMAP protocol", "himalaya CLI", "imap_client", "HIGHESTMODSEQ", "commandrun"]
timestamp: 2026-09-09T22:00:35.114040+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_170006
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI. The command returned several IMAP protocol warnings but successfully initialized the table structure.

## Facts
- Command: himalaya envelope list --account default after 2026-09-09
- Output includes imap_codec and imap_client warnings regarding missing text and unsolicited HIGHESTMODSEQ responses
- The table header for ID, FLAGS, SUBJECT, FROM, and DATE is present but the body is empty or truncated

## Concepts
- IMAP protocol
- himalaya CLI
- imap_client
- HIGHESTMODSEQ

_Importance: 2 · Confidence: 1_
