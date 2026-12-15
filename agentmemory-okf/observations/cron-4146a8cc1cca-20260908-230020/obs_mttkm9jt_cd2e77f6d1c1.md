---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mttkm9jt_cd2e77f6d1c1
tags: ["IMAP protocol", "himalaya CLI", "email envelopes", "imap_codec", "commandrun"]
timestamp: 2026-09-09T04:00:48.084415+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_230020
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the himalaya CLI. The output contains several IMAP protocol warnings indicating potential issues with the mail server response, though the command executed successfully.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09
- IMAP warnings detected: missing text in response, unsolicited HIGHESTMODSEQ, and missing UNSEEN OK untagged response
- The command output shows an empty table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- himalaya CLI
- email envelopes
- imap_codec

_Importance: 2 · Confidence: 1_
