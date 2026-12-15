---
type: CommandRun
title: List Email Envelopes
description: Querying himalaya CLI for recent email envelopes
resource: agentmemory://observation/obs_mxoj6uzh_d88a142a06ce
tags: ["CLI email client", "JSON parsing", "himalaya", "shell piping", "commandrun"]
timestamp: 2026-12-15T10:00:48.221526+00:00
source: agentmemory
session_id: local-aad05d5a2c0fee853efb2a99545f5de722156422778320eeadf85c9ed888fd10
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list recent email envelopes using the himalaya CLI. The output was parsed via a Python one-liner to provide a human-readable summary of email metadata.

## Facts
- Command used: himalaya envelope list --account default --json
- Retrieved last 30 envelopes with specific fields: date, id, flags, sender name, sender email, and subject
- Output includes various senders like EasyBacker, Kilo Support, Etsy, and Product Hunt
- Total count of envelopes retrieved was processed via python stdin piping

## Concepts
- CLI email client
- JSON parsing
- himalaya
- shell piping

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
