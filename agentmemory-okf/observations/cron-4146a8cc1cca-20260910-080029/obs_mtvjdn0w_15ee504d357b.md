---
type: CommandRun
title: List email envelopes with himalaya
description: Querying IMAP envelopes for 2026-09-09
resource: agentmemory://observation/obs_mtvjdn0w_15ee504d357b
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_client warnings", "commandrun"]
timestamp: 2026-09-10T13:01:38.374763+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_080029
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes via the himalaya CLI for a specific date. The output includes several IMAP protocol warnings but successfully displays a table of recent emails.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09
- Retrieved 3 email envelopes from 2026-09-09
- IMAP client warnings encountered regarding missing text and unsolicited HIGHESTMODSEQ responses
- Envelope IDs: 112148, 112135, 112134

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_client warnings

_Importance: 2 · Confidence: 1_
