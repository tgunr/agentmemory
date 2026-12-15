---
type: CommandRun
title: List Himalaya envelopes
description: Listing recent email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mttheiuo_9871bf7fad3f
tags: ["IMAP protocol", "CLI email client", "himalaya envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-09T02:30:48.041763+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_213006
importance: 2
confidence: 1
---
# Summary

The user ran a command to list the most recent email envelopes via the himalaya CLI. The output shows several IMAP protocol warnings but successfully displays a table of recent emails, including notifications about failed GitHub workflows.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings detected: imap_codec missing text, unsolicited HIGHESTMODSEQ, and missing UNSEEN OK response
- Retrieved 10 recent email envelopes with IDs ranging from 112112 to 112128
- Recent subjects include news from Ground News, Quora, and system notifications regarding tgunr/hermes-agent workflows

## Concepts
- IMAP protocol
- CLI email client
- himalaya envelope
- imap_codec

_Importance: 2 · Confidence: 1_
