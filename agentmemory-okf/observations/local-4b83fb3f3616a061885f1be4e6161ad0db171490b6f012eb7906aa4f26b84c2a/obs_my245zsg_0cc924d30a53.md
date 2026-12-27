---
type: CommandRun
title: himalaya envelope list --help output
description: Displaying usage and options for himalaya envelope list command
resource: agentmemory://observation/obs_my245zsg_0cc924d30a53
tags: ["CLI help documentation", "himalaya email client", "envelope list command", "commandrun"]
timestamp: 2026-12-24T22:09:00.016709+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

Ran himalaya envelope list --help to retrieve command documentation. The output describes listing envelopes ordered by date descending with options for mailbox selection, pagination, display width, recipient rendering, attachment detection, and config override.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok
- Lists envelopes for active account ordered by date descending
- Options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Default page-size fallback is 25 when config not set

## Concepts
- CLI help documentation
- himalaya email client
- envelope list command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
