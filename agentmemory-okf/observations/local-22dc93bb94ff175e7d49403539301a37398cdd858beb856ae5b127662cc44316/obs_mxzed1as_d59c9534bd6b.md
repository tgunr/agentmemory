---
type: CommandRun
title: Himalaya email subject search via terminal
description: Searched default account for subjects: deadline, urgent, action required
resource: agentmemory://observation/obs_mxzed1as_d59c9534bd6b
tags: ["himalaya CLI email search", "IMAP envelope search", "query parser syntax", "commandrun"]
timestamp: 2026-12-23T00:31:06.196156+00:00
source: agentmemory
session_id: local-22dc93bb94ff175e7d49403539301a37398cdd858beb856ae5b127662cc44316
importance: 3
confidence: 1
---
# Summary

Ran a terminal command using the himalaya CLI to search email envelopes in the default account. The deadline query returned no results, urgent returned one email from Nextdoor, and action required failed due to himalaya's query parser not supporting unquoted multi-word subject phrases.

## Facts
- Command: himalaya envelope search --account default --page-size 30 subject <query> for three subjects
- deadline search returned empty results
- urgent search found one email: ID 369446, subject "Urgent 🚨", from "Trending on Nextdoor", date 2026-12-16 22:12+00:00, size 103.24 KiB
- action required search failed with parse error: himalaya query syntax expects space between filters, 'and', 'or', or end of input; multi-word phrase not supported as-is
- Exit code 0, is_error false, duration 2337 ms

## Concepts
- himalaya CLI email search
- IMAP envelope search
- query parser syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
