---
type: CommandRun
title: List Himalaya email envelopes
description: Using himalaya CLI to fetch email metadata
resource: agentmemory://observation/obs_mtugrvj4_77a6a1a04a46
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "JSON output", "commandrun"]
timestamp: 2026-09-09T19:00:57.562449+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_140037
importance: 3
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the himalaya CLI. The output provides a JSON list of emails, though some IMAP protocol warnings were logged during the process.

## Facts
- Command used: himalaya envelope list --account default -o json
- Output contains a list of email envelopes with IDs, subjects, senders, and dates
- IMAP warnings present: missing 'text' in response and missing required UNSEEN OK untagged response
- HIGHESTMODSEQ is 15420485

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- JSON output

_Importance: 3 · Confidence: 1_
