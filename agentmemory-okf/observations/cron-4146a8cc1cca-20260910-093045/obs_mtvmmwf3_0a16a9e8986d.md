---
type: CommandRun
title: List Himalaya mail envelopes
description: Checking for existing email envelopes in the default account
resource: agentmemory://observation/obs_mtvmmwf3_0a16a9e8986d
tags: ["email envelope", "CLI mail client", "himalaya", "commandrun"]
timestamp: 2026-09-10T14:32:49.300907+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_093045
importance: 2
confidence: 1
---
# Summary

The user attempted to list the first few email envelopes in the default Himalaya account. The command returned only the table header, indicating no envelopes are currently present in the list.

## Facts
- Executed command: himalaya envelope list --account default
- Filtered out WARN messages and limited output to first 3 lines
- The output shows an empty table header with no email entries

## Concepts
- email envelope
- CLI mail client
- himalaya

_Importance: 2 · Confidence: 1_
