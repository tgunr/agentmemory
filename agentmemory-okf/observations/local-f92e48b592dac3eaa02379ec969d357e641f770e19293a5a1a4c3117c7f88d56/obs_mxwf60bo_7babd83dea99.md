---
type: CommandRun
title: Displayed himalaya envelope list CLI help
description: Ran /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40 via terminal
resource: agentmemory://observation/obs_mxwf60bo_7babd83dea99
tags: ["himalaya email CLI", "CLI help output", "command-line options", "commandrun"]
timestamp: 2026-12-20T22:30:19.428962+00:00
source: agentmemory
session_id: local-f92e48b592dac3eaa02379ec969d357e641f770e19293a5a1a4c3117c7f88d56
importance: 2
confidence: 1
---
# Summary

The user ran the himalaya email CLI help command for `envelope list` to inspect its options and behavior. The command succeeded and returned the usage synopsis plus option descriptions, confirming how envelope listing works including pagination, mailbox selection, and rendering controls.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok, no error
- himalaya envelope list lists envelopes for the active account ordered by date descending
- Options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config
- Default page-size fallback is 25 when config value is unset

## Concepts
- himalaya email CLI
- CLI help output
- command-line options

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
