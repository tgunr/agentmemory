---
type: CommandRun
title: Search email envelopes via Himalaya CLI
description: Querying 'default' and 'gmail' accounts for messages on 2026-12-14
resource: agentmemory://observation/obs_mxnzwnmg_87b3f5bf8bff
tags: ["CLI email client", "himalaya envelope search", "JSON parsing", "commandrun"]
timestamp: 2026-12-15T01:00:59.416423+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

The user ran a complex terminal command to audit emails from two different accounts using the Himalaya CLI. This was done to list and inspect the subjects and senders of emails received on 2026-12-14.

## Facts
- Executed 'himalaya envelope search' for both 'default' and 'gmail' accounts.
- The 'default' account returned 60 envelopes for the specified date.
- Output includes sender names, emails, subjects, and flags (e.g., 'seen').
- Commands used Python scripts to parse JSON output from the CLI for formatted printing.

## Concepts
- CLI email client
- himalaya envelope search
- JSON parsing

## Files
- `/tmp/hermes-verify-default.json`
- `/tmp/hermes-verify-gmail.json`
- `/tmp/hermes-gmail-err.txt`

_Importance: 3 · Confidence: 1_
