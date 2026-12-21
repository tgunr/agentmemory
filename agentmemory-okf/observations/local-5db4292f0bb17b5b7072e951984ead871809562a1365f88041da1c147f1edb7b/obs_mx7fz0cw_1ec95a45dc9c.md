---
type: CommandRun
title: Located macOS Mail INBOX.mbox directories and recent .emlx files
description: Terminal find command searched ~/Library/Mail/V10 for INBOX folders and emails newer than 2026-09-13
resource: agentmemory://observation/obs_mx7fz0cw_1ec95a45dc9c
tags: ["macOS Mail.app V10", ".emlx email message files", "INBOX.mbox directory discovery", "commandrun"]
timestamp: 2026-12-03T10:58:38.096124+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

Terminal find command located three INBOX.mbox directories under /Users/davec/Library/Mail/V10, each inside a UUID-named account folder. A second find enumerated .emlx message files modified since 2026-09-13, limited to 50 results with truncated output. The command completed successfully in 2900 ms with no errors.

## Facts
- Command ran via terminal tool with tool_call_id call-8620f0ad-c382-4199-83f0-58916bc6898d
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15
- Three INBOX.mbox directories found under /Users/davec/Library/Mail/V10 inside UUID-named account folders (C6E3F5E0-..., 93D09F21-..., 5C7C2487-...)
- Second find listed .emlx files modified since 2026-09-13, limited to 50 results; output was truncated
- Exit status ok, no error message, duration 2900 ms

## Concepts
- macOS Mail.app V10
- .emlx email message files
- INBOX.mbox directory discovery

## Files
- `/Users/davec/Library/Mail/V10`

_Importance: 5 · Confidence: 1_
