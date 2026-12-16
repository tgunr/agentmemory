---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email envelopes for the default account via himalaya CLI
resource: agentmemory://observation/obs_mtwfi8il_f69207e4008d
tags: ["IMAP protocol", "CLI envelope listing", "imap_codec", "untagged response", "commandrun"]
timestamp: 2026-09-11T04:01:00.567318+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_230028
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes for a specific date using the himalaya CLI. While the command succeeded, the IMAP client emitted several warnings regarding protocol response rectification and untagged status messages.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11
- IMAP protocol warnings observed regarding missing text and unsolicited HIGHESTMODSEQ responses
- The command output includes a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- CLI envelope listing
- imap_codec
- untagged response

_Importance: 3 · Confidence: 1_
