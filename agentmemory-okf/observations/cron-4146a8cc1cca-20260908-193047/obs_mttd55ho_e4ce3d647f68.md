---
type: CommandRun
title: List Himalaya email envelopes
description: Querying mail envelopes for the default account since 2026-09-08
resource: agentmemory://observation/obs_mttd55ho_e4ce3d647f68
tags: ["IMAP protocol", "himalaya CLI", "email envelopes", "imap_codec", "commandrun"]
timestamp: 2026-09-09T00:31:32.360673+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_193047
importance: 2
confidence: 1
---
# Summary

The user attempted to list recent email envelopes using the himalaya CLI. The command executed successfully but returned no results for the specified timeframe, accompanied by several IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-08
- IMAP warnings detected regarding missing text and unsolicited status responses
- HIGHESTMODSEQ is 15416250
- The command returned an empty table header, indicating no envelopes matched the date criteria

## Concepts
- IMAP protocol
- himalaya CLI
- email envelopes
- imap_codec

_Importance: 2 · Confidence: 1_
