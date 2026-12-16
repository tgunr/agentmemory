---
type: CommandRun
title: List email envelopes via himalaya
description: Querying default IMAP account for recent messages
resource: agentmemory://observation/obs_mttlop77_ad88db1c8724
tags: ["IMAP protocol", "CLI email client", "himalaya", "JSON output", "commandrun"]
timestamp: 2026-09-09T04:30:41.294139+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_233024
importance: 3
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes in JSON format using the himalaya CLI. The output provides metadata for recent emails, including subjects, senders, and flags, while also revealing some IMAP protocol warnings.

## Facts
- Command used: `himalaya envelope list --account default -o json`
- Retrieved 10 recent email envelopes with IDs ranging from 112119 to 112129
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- Includes GitHub notification for 'tgunr/hermes-agent' workflow failure

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- JSON output

_Importance: 3 · Confidence: 1_
