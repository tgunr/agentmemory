---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to fetch and format email metadata
resource: agentmemory://observation/obs_mtwn15xt_cfcfe3627210
tags: ["CLI email client", "himalaya", "JSON processing", "commandrun"]
timestamp: 2026-09-11T07:31:41.005066+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_023059
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the latest email envelopes using the himalaya CLI. This was done to quickly scan recent email subjects and senders via a piped Python script.

## Facts
- Command used: himalaya -o json envelope list
- Output was processed via python3 to display date, sender, and subject
- Displayed the 20 most recent email entries
- Emails include notifications from GitHub (factor/factor, tgunr/hermes-agent), Quora, Ground Newsletter, Ollama, and Kilo

## Concepts
- CLI email client
- himalaya
- JSON processing

## Files
- `none`

_Importance: 2 · Confidence: 1_
