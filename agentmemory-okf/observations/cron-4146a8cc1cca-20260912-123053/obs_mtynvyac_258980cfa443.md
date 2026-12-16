---
type: CommandRun
title: List email envelopes via himalaya
description: Querying the default account for recent messages
resource: agentmemory://observation/obs_mtynvyac_258980cfa443
tags: ["IMAP protocol", "email envelope", "himalaya CLI", "imap_codec", "commandrun"]
timestamp: 2026-09-12T17:31:09.773316+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_123053
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes for the current date using the himalaya tool. The output displays a table of messages with IDs, flags, subjects, senders, and timestamps, while also revealing some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default date "2026-09-12"
- The command output shows several recent emails including security alerts and system monitoring notifications.
- IMAP client warnings were observed regarding missing 'text' fields and unsolicited HIGHESTMODSEQ responses.

## Concepts
- IMAP protocol
- email envelope
- himalaya CLI
- imap_codec

_Importance: 2 · Confidence: 1_
