---
type: CommandRun
title: List email envelopes via himalaya
description: Retrieving recent email metadata using himalaya and python
resource: agentmemory://observation/obs_mtuk09wd_8f8193410cb1
tags: ["email envelope", "himalaya CLI", "JSON parsing", "system monitoring alerts", "commandrun"]
timestamp: 2026-09-09T20:31:28.278008+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_153052
importance: 2
confidence: 1
---
# Summary

The user executed a command to list recent email envelopes. This provides a high-level overview of recent communications, including system alerts from GitHub and Netdata, which may be relevant for debugging or monitoring.

## Facts
- Used 'himalaya envelope list' to fetch the last 50 email envelopes in JSON format.
- Parsed JSON output via python3 to display ID, date, sender, and subject.
- Received multiple notifications including GitHub run failures for tgunr/warp and tgunr/hermes-agent.
- Received Netdata monitoring alerts regarding web log status (successful, bad requests, redirects).

## Concepts
- email envelope
- himalaya CLI
- JSON parsing
- system monitoring alerts

## Files
- `none`

_Importance: 2 · Confidence: 1_
