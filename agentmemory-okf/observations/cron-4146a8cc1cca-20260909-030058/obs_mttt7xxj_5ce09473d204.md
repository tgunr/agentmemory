---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail envelopes after 2026-09-08 via himalaya CLI
resource: agentmemory://observation/obs_mttt7xxj_5ce09473d204
tags: ["IMAP protocol", "himalaya CLI", "mail envelope", "imap_codec", "commandrun"]
timestamp: 2026-09-09T08:01:36.383700+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_030058
importance: 2
confidence: 1
---
# Summary

The user attempted to list mail envelopes created after 2026-09-08 using the himalaya CLI. The command executed successfully but returned no envelopes, despite several IMAP protocol warnings in the logs.

## Facts
- Command used: himalaya envelope list --account default
- The command returned an empty list []
- IMAP warnings observed: imap_codec::response rectified missing text and imap_client::tasks::resolver received unsolicited HIGHESTMODSEQ

## Concepts
- IMAP protocol
- himalaya CLI
- mail envelope
- imap_codec

_Importance: 2 · Confidence: 1_
