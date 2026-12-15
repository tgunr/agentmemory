---
type: CommandRun
title: List Himalaya Envelopes
description: Retrieving recent email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mtr6wfau_b4ac3655f83b
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_client warnings", "commandrun"]
timestamp: 2026-09-07T12:01:15.098462+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_070027
importance: 3
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes via the himalaya CLI. The command returned a table of recent emails, although the underlying IMAP client logged several warnings related to protocol responses.

## Facts
- Command used: himalaya envelope list --account default
- Date range filtered: 2026-09-04 to 2026-09-08
- Output includes ID, FLAGS, SUBJECT, FROM, and DATE
- IMAP client warnings observed regarding missing UNSEEN OK untagged responses and HIGHESTMODSEQ

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_client warnings

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
