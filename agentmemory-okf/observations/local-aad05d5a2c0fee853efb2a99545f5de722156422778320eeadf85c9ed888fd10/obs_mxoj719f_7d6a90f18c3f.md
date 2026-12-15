---
type: CommandRun
title: List email envelopes via himalaya
description: Running himalaya CLI with python post-processing
resource: agentmemory://observation/obs_mxoj719f_7d6a90f18c3f
tags: ["CLI email client", "JSON parsing", "himalaya", "commandrun"]
timestamp: 2026-12-15T10:00:56.355081+00:00
source: agentmemory
session_id: local-aad05d5a2c0fee853efb2a99545f5de722156422778320eeadf85c9ed888fd10
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list recent email envelopes using the himalaya CLI. The output was parsed via a Python one-liner to provide a readable pipe-delimited summary of email metadata.

## Facts
- Used 'himalaya envelope list' command with --account default and --json flags
- Extracted: date, id, flags, sender name, sender email, and subject
- Retrieved last 30 envelopes with a page size of 3
- Total count retrieved was part of the python script output

## Concepts
- CLI email client
- JSON parsing
- himalaya

## Files
- `N/A`

_Importance: 2 · Confidence: 1_
