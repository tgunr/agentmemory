---
type: CommandRun
title: himalaya IMAP search fails: no backend configured for default account
description: Terminal tool executed himalaya command via post_tool_call hook
resource: agentmemory://observation/obs_mx7fvv8e_809ada11fb72
tags: ["himalaya", "IMAP backend configuration", "email CLI", "commandrun"]
timestamp: 2026-12-03T10:56:11.486710+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

The terminal tool ran a himalaya command to search IMAP email envelopes in the INBOX after 2026-09-13, but himalaya returned an error because no IMAP backend is configured for the `default` account. Despite the application-level error, the shell command exited with code 0 and the hook reported status ok.

## Facts
- Tool: terminal; command: himalaya -a default --backend imap envelope search --json --mailbox INBOX after 2026-09-13 order by date desc -s 200
- himalaya error: No backend matching `imap` is configured for this account
- Shell exit code: 0; tool duration: 93ms; hook status: ok
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15

## Concepts
- himalaya
- IMAP backend configuration
- email CLI

_Importance: 3 · Confidence: 1_
