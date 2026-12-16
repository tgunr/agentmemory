---
type: CommandRun
title: List Himalaya email envelopes
description: Counting unread or available envelopes in the inbox
resource: agentmemory://observation/obs_mtreghij_96c689da277f
tags: ["email client", "himalaya", "CLI automation", "commandrun"]
timestamp: 2026-09-07T15:32:48.421388+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_103055
importance: 2
confidence: 1
---
# Summary

The agent executed a terminal command to list envelopes in the default Himalaya account's inbox. The count of 23 indicates the current volume of messages/envelopes available for processing.

## Facts
- Command used: himalaya --config ~/.config/himalaya/config.toml envelope list --account default --folder inbox
- The command counts rows starting with '|' using grep -c
- Found 23 envelopes in the inbox

## Concepts
- email client
- himalaya
- CLI automation

## Files
- `~/.config/himalaya/config.toml`

_Importance: 2 · Confidence: 1_
