---
type: CommandRun
title: List Email Envelopes
description: Running himalaya envelope list for 2026-09-07
resource: agentmemory://observation/obs_mts0widp_8bc9098eeb53
tags: ["IMAP protocol", "CLI email client", "himalaya", "imap_codec", "commandrun"]
timestamp: 2026-09-08T02:01:07.565395+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_210032
importance: 2
confidence: 1
---
# Summary

The user listed email envelopes for the previous day using the himalaya CLI. The output includes several warnings from the IMAP codec and client, but successfully retrieves a list of recent emails including build failure notifications.

## Facts
- Command: himalaya envelope list --account default date 2026-09-07
- IMAP warnings detected regarding missing text and untagged responses (HIGHESTMODSEQ)
- Found multiple emails, including failure notifications from Dave Carlton regarding [tgunr/hermes-agent] and [tgunr/warp]

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- imap_codec

_Importance: 2 · Confidence: 1_
