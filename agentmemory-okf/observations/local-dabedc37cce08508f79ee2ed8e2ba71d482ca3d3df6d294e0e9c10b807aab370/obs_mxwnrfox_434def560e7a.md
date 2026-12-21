---
type: CommandRun
title: himalaya envelope list --help output captured
description: Terminal command showing envelope list CLI options
resource: agentmemory://observation/obs_mxwnrfox_434def560e7a
tags: ["CLI help output", "email envelope listing", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T02:30:56.049490+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

Ran himalaya envelope list --help to explore CLI options for listing email envelopes. The command succeeded and documented available flags for mailbox selection, pagination, display width, recipient rendering, attachment detection, and config override.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -40
- Exit code: 0, no error
- Lists envelopes ordered by date descending (most recent first)
- Options: --mailbox, --page (default 1), --page-size (default 25), --max-width, --recipient, --has-attachment, --config
- Mailbox aliases looked up case-insensitively against [mailbox.alias]; raw backend ids accepted

## Concepts
- CLI help output
- email envelope listing
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
