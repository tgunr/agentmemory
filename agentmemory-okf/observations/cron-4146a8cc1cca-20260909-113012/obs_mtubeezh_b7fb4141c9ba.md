---
type: CommandRun
title: List Himalaya email envelopes
description: Querying imap account via himalaya CLI
resource: agentmemory://observation/obs_mtubeezh_b7fb4141c9ba
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-09T16:30:31.510133+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_113012
importance: 2
confidence: 1
---
# Summary

The user listed the recent email envelopes using the himalaya CLI. The output contains both email metadata and several IMAP protocol warnings from the client library.

## Facts
- Command executed: himalaya envelope list --account default -s 50
- Output shows several IMAP warnings regarding imap_codec and missing UNSEEN OK responses
- List includes recent emails from Netdata Cloud, Dave Carlton, and others
- HIGHESTMODSEQ is 15420178

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

## Files
- `None`

_Importance: 2 · Confidence: 1_
