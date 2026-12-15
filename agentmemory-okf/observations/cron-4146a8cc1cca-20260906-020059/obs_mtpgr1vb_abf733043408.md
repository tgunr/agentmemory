---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes for a specific date via CLI
resource: agentmemory://observation/obs_mtpgr1vb_abf733043408
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-06T07:01:28.244769+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_020059
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes for the current date using the himalaya CLI. The command returned one email from Quora Digest despite several IMAP-related warnings in the log output.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-06
- Found one email entry with ID 112076
- Subject: "My 19 year old daughter lived at my house, but usually worked at night. She was not ho..."
- Sender: Quora Digest
- Timestamp: 2026-09-06 06:53+00:00
- IMAP warnings observed regarding missing text in codec and missing UNSEEN OK untagged response

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
