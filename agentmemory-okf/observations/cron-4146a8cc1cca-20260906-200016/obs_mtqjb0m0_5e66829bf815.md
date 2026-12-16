---
type: CommandRun
title: List Himalaya envelopes
description: Running himalaya envelope list for the current date
resource: agentmemory://observation/obs_mtqjb0m0_5e66829bf815
tags: ["IMAP protocol", "CLI tool", "imap_codec", "unsolicited response", "commandrun"]
timestamp: 2026-09-07T01:00:45.137950+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_200016
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI. While the command succeeded, the output contains several IMAP protocol warnings related to codec rectification and untagged responses.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-07
- IMAP warnings detected regarding missing text and unsolicited HIGHESTMODSEQ response
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI tool
- imap_codec
- unsolicited response

_Importance: 2 · Confidence: 1_
