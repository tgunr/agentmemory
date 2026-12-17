---
type: CommandRun
title: IMAP mailbox search failure
description: Attempted to search email using himalaya CLI
resource: agentmemory://observation/obs_mxq9i57c_2968eb388f3b
tags: ["IMAP", "himalaya CLI", "mailbox selection", "commandrun"]
timestamp: 2026-12-16T15:05:10.872754+00:00
source: agentmemory
session_id: local-7c926a19f7cf33e9fc0671a1d85cb7ca5212ac8bc03ddb42a1d6ff146ff91ceb
importance: 3
confidence: 1
---
# Summary

The agent attempted to search for emails from "frank" using the himalaya CLI. The command failed because the specified mailbox "All Mail" could not be found on the IMAP server.

## Facts
- Command executed: $H envelope search --account default -m "All Mail" -p 1 -s 5 "from frank"
- Error received: IMAP SELECT failed: NO Mailbox does not exist
- The tool suggested running with --log-level for more verbose logs

## Concepts
- IMAP
- himalaya CLI
- mailbox selection

_Importance: 3 · Confidence: 1_
