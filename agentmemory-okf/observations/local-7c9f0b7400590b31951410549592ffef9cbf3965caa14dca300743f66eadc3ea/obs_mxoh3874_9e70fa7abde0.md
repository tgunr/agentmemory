---
type: CommandRun
title: Search email envelopes via himalaya
description: Querying default and gmail accounts for messages after 2026-12-14
resource: agentmemory://observation/obs_mxoh3874_9e70fa7abde0
tags: ["CLI email client", "himalaya", "shell piping", "JSON parsing", "commandrun"]
timestamp: 2026-12-15T09:01:59.488769+00:00
source: agentmemory
session_id: local-7c9f0b7400590b31951410549592ffef9cbf3965caa14dca300743f66eadc3ea
importance: 3
confidence: 1
---
# Summary

The user executed a complex shell pipeline to search for recent emails across two different email accounts (default and gmail) using the himalaya tool. The command extracts specific metadata from the JSON output to provide a human-readable list of recent messages.

## Facts
- Used himalaya CLI to search INBOX envelopes
- Commands used timeout 60s to prevent hanging
- Output parsed via python3 to extract ID, date, email, and subject
- Results returned 6 recent emails from the default account; gmail account returned no results after the delimiter

## Concepts
- CLI email client
- himalaya
- shell piping
- JSON parsing

_Importance: 3 · Confidence: 1_
