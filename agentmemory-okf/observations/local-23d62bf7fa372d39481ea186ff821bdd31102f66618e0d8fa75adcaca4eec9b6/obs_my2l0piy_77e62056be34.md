---
type: CommandRun
title: himalaya email read fails with FETCH no body error
description: Reading Gmail messages 175567 and 175566 via terminal
resource: agentmemory://observation/obs_my2l0piy_77e62056be34
tags: ["himalaya email client", "IMAP FETCH command", "Gmail", "commandrun"]
timestamp: 2026-12-25T06:00:46.906690+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read two Gmail messages (IDs 175567 and 175566) using the himalaya CLI email client. Both reads failed with "FETCH returned no body for the requested message," indicating the IMAP server did not return message bodies for those IDs. The command completed with exit code 0 and no tool-level error, so the failure is at the application/protocol level rather than the shell level.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 175567 and 175566, piped through head -50
- Both messages returned error: FETCH returned no body for the requested message
- Tool exit_code: 0 despite the application-level error output
- Command duration: 1537 ms, tool status: ok, is_error: false
- Suggested fix from output: run with --log-level for verbose logs

## Concepts
- himalaya email client
- IMAP FETCH command
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
