---
type: CommandRun
title: List Himalaya mail envelopes
description: Querying mail envelopes for the current date
resource: agentmemory://observation/obs_mtynwvfk_1ed5f447fee1
tags: ["email client", "himalaya", "mail envelope", "commandrun"]
timestamp: 2026-09-12T17:31:52.727923+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_123053
importance: 2
confidence: 0.9
---
# Summary

The user attempted to list mail envelopes for the default account starting from 2026-09-12. The command executed successfully but returned no mail records for that timeframe.

## Facts
- Command used: himalaya envelope list --account default after "2026-09-12"
- Output returned an empty table header with no actual mail entries

## Concepts
- email client
- himalaya
- mail envelope

_Importance: 2 · Confidence: 0.9_
