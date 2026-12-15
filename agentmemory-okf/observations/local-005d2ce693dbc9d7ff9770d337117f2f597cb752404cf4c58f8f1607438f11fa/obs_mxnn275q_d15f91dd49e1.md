---
type: CommandRun
title: Search Gmail envelopes
description: Using himalaya CLI to list recent email messages
resource: agentmemory://observation/obs_mxnn275q_d15f91dd49e1
tags: ["CLI email client", "himalaya", "Gmail API", "JSON parsing", "commandrun"]
timestamp: 2026-12-14T19:01:23.006957+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command via the himalaya CLI to search for Gmail message envelopes received after 2026-12-13. The output provides a JSON list of recent emails, including subjects, senders, and timestamps.

## Facts
- Command used: himalaya --account gmail envelope search --json --page-size 50 after 2026-12-13
- Recent emails include "Security alert" from Google and multiple "Hermes Agent" threads
- Email addresses involved: davec@carltontc.com, davec@mac.com, davec@polymicro.net

## Concepts
- CLI email client
- himalaya
- Gmail API
- JSON parsing

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
