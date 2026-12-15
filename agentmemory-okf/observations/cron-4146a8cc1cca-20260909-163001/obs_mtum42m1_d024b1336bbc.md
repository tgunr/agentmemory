---
type: CommandRun
title: List email envelopes via Himalaya
description: Using himalaya CLI to fetch recent emails for 2026-09-09
resource: agentmemory://observation/obs_mtum42m1_d024b1336bbc
tags: ["IMAP protocol", "email client", "CLI tool", "himalaya", "commandrun"]
timestamp: 2026-09-09T21:30:24.689693+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_163001
importance: 2
confidence: 1
---
# Summary

The user ran a command to list email envelopes using the himalaya CLI. The command returned a list of recent emails and surfaced some IMAP protocol warnings from the client's codec and resolver.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-09
- Output contains several IMAP client warnings regarding missing 'text' and untagged 'HIGHESTMODSEQ' responses
- Retrieved 10 email entries with IDs ranging from 112140 to 112149
- Emails include subjects from Internxt, Suno, Basic Memory, VEVOR, Total Phase, Quora Digest, and Netdata Cloud

## Concepts
- IMAP protocol
- email client
- CLI tool
- himalaya

## Files
- `none`

_Importance: 2 · Confidence: 1_
