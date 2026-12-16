---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via CLI
resource: agentmemory://observation/obs_mtpjxzf9_27de47989aef
tags: ["IMAP protocol", "email envelope", "himalaya cli", "imap_codec", "commandrun"]
timestamp: 2026-09-06T08:30:50.510341+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_033013
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes from the default account since 2026-09-06. The command completed successfully but returned no matching envelopes, and the log shows minor IMAP protocol warnings.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-06
- The command returned an empty list of envelopes for the specified date
- IMAP warnings were detected regarding missing text and unsolicited HIGHESTMODSEQ status

## Concepts
- IMAP protocol
- email envelope
- himalaya cli
- imap_codec

_Importance: 2 · Confidence: 1_
