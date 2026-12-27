---
type: CommandRun
title: Himalaya email read failed: no message body
description: Terminal command to fetch message 267842 returned empty body error
resource: agentmemory://observation/obs_my35dkvq_88b5fb7c0d40
tags: ["himalaya", "IMAP email fetch", "terminal command pipeline", "commandrun"]
timestamp: 2026-12-25T15:30:39.734460+00:00
source: agentmemory
session_id: local-563be04292928b717cba6eac540852f7ca0523fbb849321a7b0f2e696dcd11be
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 267842 from the default account using himalaya. The IMAP FETCH operation returned no body for the message, generating an error despite the shell pipeline reporting exit code 0. The command completed in 1141 ms and suggested enabling verbose logging for more details.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --account default 267842 2>&1 | head -50; echo "EXIT:$?"
- Error returned: FETCH returned no body for the requested message
- Reported exit code: 0 (pipeline masked actual failure)
- Duration: 1141 ms; account: default; message ID: 267842
- Suggestion from output: run with --log-level for verbose logs

## Concepts
- himalaya
- IMAP email fetch
- terminal command pipeline

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
