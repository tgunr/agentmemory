---
type: CommandRun
title: himalaya folder list unrecognized subcommand
description: CLI version lacks 'folder' subcommand for both accounts
resource: agentmemory://observation/obs_my0wzl18_6b506b0c8f38
tags: ["himalaya CLI", "email account inspection", "commandrun"]
timestamp: 2026-12-24T02:00:17.468986+00:00
source: agentmemory
session_id: local-870e002dca4e484b729d0c79aaa8916e2eb503b2bfed3c2257fb550beb705073
importance: 3
confidence: 1
---
# Summary

The attempted himalaya folder listing failed because this installed version does not recognize the 'folder' subcommand. Both configured accounts (default and gmail) were affected. The next step is to inspect himalaya --help to find the available mailbox/folder listing command.

## Facts
- Command ran himalaya folder list for default and gmail accounts
- Both invocations returned error: unrecognized subcommand 'folder'
- Exit code reported 0 due to piped head/echo chain
- Need to discover the correct subcommand name (e.g., mailbox/folders) via --help

## Concepts
- himalaya CLI
- email account inspection

_Importance: 3 · Confidence: 1_
