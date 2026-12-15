---
type: CommandRun
title: List Himalaya Envelopes
description: Querying email envelopes for the default account
resource: agentmemory://observation/obs_mtz0ra1l_618c7f1203ad
tags: ["CLI email management", "Himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-12T23:31:26.740260+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_183043
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes via the Himalaya CLI for the default account since 2026-09-12. The command returned an empty table, indicating no envelopes match the specified date criteria.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12
- Output filtered to exclude WARN messages
- The returned list is empty (only table headers present)

## Concepts
- CLI email management
- Himalaya
- envelope list

_Importance: 2 · Confidence: 1_
