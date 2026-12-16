---
type: CommandRun
title: List recent email envelopes
description: Using himalaya CLI to fetch recent communications
resource: agentmemory://observation/obs_mtepulif_6362e0c5a139
tags: ["CLI email client", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-08-29T18:30:42.275233+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_133000
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes via the himalaya CLI. This provides a snapshot of recent incoming communications, including system alerts and technical updates.

## Facts
- Command used: himalaya envelope list --account default
- Filters applied: messages after 2026-08-22
- Total rows found: 10
- Recent subjects include CI/CD failures (hermes-agent), model updates (Ollama GLM 5.3), and system alerts (Netdata Cloud)

## Concepts
- CLI email client
- himalaya
- envelope list

## Files
- `/tmp/inbox_recent.txt`

_Importance: 2 · Confidence: 1_
