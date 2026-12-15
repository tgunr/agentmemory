---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list for the default account
resource: agentmemory://observation/obs_mtf0k0b8_8b61fea4f582
tags: ["IMAP protocol", "CLI email client", "CI/CD failure notification", "himalaya", "commandrun"]
timestamp: 2026-08-29T23:30:24.015701+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_183003
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes using the Himalaya CLI. The output shows several IMAP protocol warnings but successfully displays a table of recent messages, including important CI/CD failure notifications.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-29
- IMAP warnings observed regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Recent email subjects include CI/CD failures ([tgunr/hermes-agent] Run failed) and various newsletters
- Email IDs range from 111921 to 111928

## Concepts
- IMAP protocol
- CLI email client
- CI/CD failure notification
- himalaya

## Files
- `None`

_Importance: 2 · Confidence: 1_
