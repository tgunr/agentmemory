---
type: CommandRun
title: Himalaya CLI --filter flag rejected for unread email listing
description: Shell loop over default and gmail accounts failed with argument error
resource: agentmemory://observation/obs_my25zzah_a88a198db5ef
tags: ["CLI email client", "himalaya", "command-line argument validation", "commandrun"]
timestamp: 2026-12-24T23:00:18.665914+00:00
source: agentmemory
session_id: local-e224578170defd718e506661af934e80b69804df112092706ef0481950970a23
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to list unread emails via the himalaya CLI for the default and gmail accounts, but the --filter flag is unsupported by himalaya envelope list. The command exited with code 0 but produced errors for both accounts, so no email headers or messages were fetched. The valid usage requires only --account without filtering options.

## Facts
- Tool: terminal, exit_code: 0, duration: 269ms
- Command iterated accounts "default" and "gmail" running himalaya envelope list --account $acct --filter new --page-size 20
- Both accounts returned: error: unexpected argument '--filter' found
- Correct usage per CLI: himalaya envelope list --account <NAME>
- No email data was retrieved for either account

## Concepts
- CLI email client
- himalaya
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
