---
type: CommandRun
title: List Himalaya email envelopes
description: Querying email accounts via himalaya CLI
resource: agentmemory://observation/obs_mtzbg5mv_4f9fcfc427b1
tags: ["IMAP protocol", "CLI email client", "himalaya", "JSON output parsing", "commandrun"]
timestamp: 2026-09-13T04:30:43.586277+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_233026
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes using the himalaya CLI. The output contains both IMAP protocol warnings and a structured JSON list of email headers including subjects, senders, and dates.

## Facts
- Command: himalaya envelope list --account default -o json
- The command returned a JSON list of recent email messages
- IMAP warnings detected: imap_codec missing text and imap_client missing UNSEEN OK response
- HIGHESTMODSEQ is 15437022

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- JSON output parsing

_Importance: 3 · Confidence: 1_
