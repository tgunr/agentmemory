---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing python script to query multiple email accounts
resource: agentmemory://observation/obs_mxnzwzhq_739bb4e192a1
tags: ["CLI automation", "email envelope", "himalaya cli", "JSON parsing", "commandrun"]
timestamp: 2026-12-15T01:01:14.798950+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

The user ran a Python script that interfaces with the Himalaya CLI to fetch and format the most recent email envelopes from both the default and gmail accounts. This was used to inspect recent communications and their metadata.

## Facts
- Used 'himalaya' CLI tool to list envelopes for 'default' and 'gmail' accounts.
- Successfully retrieved lists of recent emails including IDs, dates, senders, and subjects.
- Retrieved approximately 15 envelopes per account using JSON output parsing.

## Concepts
- CLI automation
- email envelope
- himalaya cli
- JSON parsing

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
