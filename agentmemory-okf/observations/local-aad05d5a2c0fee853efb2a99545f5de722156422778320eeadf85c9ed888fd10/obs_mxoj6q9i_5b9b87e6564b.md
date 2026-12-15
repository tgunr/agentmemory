---
type: CommandRun
title: List Gmail envelopes via Himalaya
description: Using terminal to fetch recent email metadata
resource: agentmemory://observation/obs_mxoj6q9i_5b9b87e6564b
tags: ["CLI email client", "JSON parsing", "himalaya", "Gmail API", "commandrun"]
timestamp: 2026-12-15T10:00:42.102405+00:00
source: agentmemory
session_id: local-aad05d5a2c0fee853efb2a99545f5de722156422778320eeadf85c9ed888fd10
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list recent Gmail messages using the Himalaya CLI. The output was piped through a Python script to format the JSON data into a readable pipe-delimited list of email metadata.

## Facts
- Command used: himalaya envelope list --account gmail --json
- Retrieved 6 recent envelopes from the last 30 days
- Parsed output includes date, ID, flags, sender name, sender email, and subject

## Concepts
- CLI email client
- JSON parsing
- himalaya
- Gmail API

## Files
- `none`

_Importance: 3 · Confidence: 1_
