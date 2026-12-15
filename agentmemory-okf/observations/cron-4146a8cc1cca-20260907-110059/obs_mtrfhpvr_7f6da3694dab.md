---
type: CommandRun
title: List Himalaya email envelopes
description: Exporting email envelope list to JSON
resource: agentmemory://observation/obs_mtrfhpvr_7f6da3694dab
tags: ["email client", "CLI", "Himalaya", "envelope list", "commandrun"]
timestamp: 2026-09-07T16:01:45.537674+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_110059
importance: 3
confidence: 1
---
# Summary

The user executed a command to list all email envelopes using the Himalaya CLI. The resulting data was saved to a temporary JSON file for further processing or inspection.

## Facts
- Command used: himalaya envelope list --account default --format json
- Output redirected to /tmp/email-list.json
- Exit code 0 indicates successful execution

## Concepts
- email client
- CLI
- Himalaya
- envelope list

## Files
- `/tmp/email-list.json`

_Importance: 3 · Confidence: 1_
