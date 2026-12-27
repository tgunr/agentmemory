---
type: CommandRun
title: himalaya envelope list fails with invalid --folder argument
description: Terminal command error while listing email envelopes
resource: agentmemory://observation/obs_mxzs9oq0_e5c9a9feae34
tags: ["himalaya email CLI", "command-line argument validation", "envelope list", "commandrun"]
timestamp: 2026-12-23T07:00:24.552811+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using the himalaya CLI with an invalid --folder INBOX flag. The CLI rejected the argument because envelope list only accepts --account <NAME>. The command did not crash, but returned a usage error indicating incorrect CLI syntax.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 15 2>&1 | tail -40
- Error: unexpected argument '--folder' found
- Valid usage: himalaya envelope list --account <NAME>
- Exit code: 0, status: ok, is_error: false

## Concepts
- himalaya email CLI
- command-line argument validation
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
