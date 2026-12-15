---
type: CommandRun
title: List Himalaya Envelopes
description: Running imap-based envelope list via himalaya CLI
resource: agentmemory://observation/obs_mtqrwymh_404fff3a5382
tags: ["IMAP", "himalaya CLI", "email envelopes", "imap_codec", "commandrun"]
timestamp: 2026-09-07T05:01:45.923600+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_000051
importance: 2
confidence: 1
---
# Summary

The user listed the most recent email envelopes using the himalaya CLI. The output shows several warnings related to IMAP protocol handling but successfully displays a table of recent emails.

## Facts
- Command used: himalaya envelope list --account default
- IMAP warnings detected regarding imap_codec and missing UNSEEN OK untagged responses
- HIGHESTMODSEQ is 15408576
- Retrieved 10 recent email envelopes with IDs ranging from 112080 to 112094

## Concepts
- IMAP
- himalaya CLI
- email envelopes
- imap_codec

_Importance: 2 · Confidence: 1_
