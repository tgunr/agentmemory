---
type: CommandRun
title: List Himalaya envelopes
description: Executing himalaya envelope list for current date
resource: agentmemory://observation/obs_mtz75nj9_a12298c164ae
tags: ["IMAP protocol", "CLI tool", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-13T02:30:35.103301+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_213010
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI tool. While the command executed successfully, the IMAP client reported several warnings regarding response handling and untagged status messages.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-13
- IMAP warnings encountered regarding missing text rectification and unsolicited HIGHESTMODSEQ status
- The command output provides a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI tool
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
