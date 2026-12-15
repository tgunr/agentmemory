---
type: CommandRun
title: List Himalaya Envelopes
description: Querying IMAP envelopes via terminal command
resource: agentmemory://observation/obs_mtqrwd30_85fb7ad522ce
tags: ["IMAP protocol", "email envelope", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-07T05:01:18.004368+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_000051
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account created after 2026-09-06. No envelopes were found for the specified period, though the IMAP client reported several protocol-level warnings during the connection.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-06
- The command returned an empty list of envelopes (only headers present)
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses

## Concepts
- IMAP protocol
- email envelope
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
