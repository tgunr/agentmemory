---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: Ran himalaya envelope list for gmail account, page size 5
resource: agentmemory://observation/obs_mxy8j9pw_492fbec3a480
tags: ["himalaya CLI", "Gmail", "email envelope list", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T05:00:13.172085+00:00
source: agentmemory
session_id: local-6d44a6633e0b527624034a814d8a8f413851938d8fdf15ce57525f16dc321f00
importance: 3
confidence: 1
---
# Summary

A terminal command successfully queried the Gmail account using the himalaya CLI envelope list command, returning five recent emails. All results are replies to "Hermes Agent" from davec@mac.com on December 21, 2026, indicating an active email thread being monitored or processed.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 5 2&>1 | head -20
- Exit code 0, duration 816ms, status ok, no error
- Returned 5 emails all with subject "Re: Hermes Agent" from davec@mac.com
- Email IDs 114875 through 114879, dates 2026-12-21 19:32-06:00 to 22:30-06:00
- Message sizes range from 8.55 KiB to 10.94 KiB

## Concepts
- himalaya CLI
- Gmail
- email envelope list
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
