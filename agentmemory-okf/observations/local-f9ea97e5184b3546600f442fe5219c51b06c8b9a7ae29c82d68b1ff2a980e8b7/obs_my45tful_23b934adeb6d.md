---
type: file_write
title: Wrote readmsg.py email triage utility script
description: Created /tmp/triage/readmsg.py to extract and print email bodies via himalaya CLI
resource: agentmemory://observation/obs_my45tful_23b934adeb6d
tags: ["email triage", "himalaya CLI", "HTML stripping", "Python scripting", "file_write"]
timestamp: 2026-12-26T08:30:45.885863+00:00
source: agentmemory
session_id: local-f9ea97e5184b3546600f442fe5219c51b06c8b9a7ae29c82d68b1ff2a980e8b7
importance: 5
confidence: 1
---
# Summary

A Python utility script was written to /tmp/triage/readmsg.py that reads triage email envelopes from JSON, matches messages by keyword in subject or sender, extracts and cleans the message body using the himalaya CLI, and prints matching messages with headers. The write succeeded with lint passing and no errors.

## Facts
- Tool: write_file, path: /tmp/triage/readmsg.py, resolved: /private/tmp/triage/readmsg.py
- Bytes written: 1510, dirs_created: true, verified: true, lint status: ok
- Script uses himalaya CLI at /opt/homebrew/bin/himalaya to read messages by account and message ID
- Filters envelopes by keywords in subject/from, strips HTML tags and entities, prints first 2500 chars of body
- Usage: python readmsg.py <acct> <key1> [key2...]

## Concepts
- email triage
- himalaya CLI
- HTML stripping
- Python scripting

## Files
- `/tmp/triage/readmsg.py`
- `/private/tmp/triage/readmsg.py`

_Importance: 5 · Confidence: 1_
