---
type: CommandRun
title: List Himalaya email envelopes
description: Querying mail envelopes via CLI for the default account
resource: agentmemory://observation/obs_mtos32ac_23451fd233ab
tags: ["IMAP protocol", "email envelope", "himalaya cli", "imap_codec", "commandrun"]
timestamp: 2026-09-05T19:30:58.253476+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_143017
importance: 3
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. While the command succeeded, the IMAP backend reported several warnings related to response rectification and untagged status messages.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-05
- Output contains IMAP protocol warnings regarding missing text and untagged status responses
- HIGHESTMODSEQ is 15404373
- The command output provides a table header for ID, FLAGS, SUBJECT, FROM, and DATE

## Concepts
- IMAP protocol
- email envelope
- himalaya cli
- imap_codec

_Importance: 3 · Confidence: 1_
