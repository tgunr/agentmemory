---
type: CommandRun
title: List email envelopes via Himalaya
description: Running himalaya envelope list for current date
resource: agentmemory://observation/obs_mtvjcv54_6c442fb80218
tags: ["IMAP", "CLI email client", "envelope listing", "commandrun"]
timestamp: 2026-09-10T13:01:02.238991+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_080029
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the Himalaya CLI. The output shows several IMAP connection warnings but successfully returns a table of recent emails, including build system alerts.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-10
- IMAP client warnings present regarding missing text and HIGHESTMODSEQ responses
- Recent emails include build failure notifications from tgunr/warp and tgunr/hermes-agent
- Email IDs 112152 to 112156 were retrieved

## Concepts
- IMAP
- CLI email client
- envelope listing

_Importance: 2 · Confidence: 1_
