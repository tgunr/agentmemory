---
type: CommandRun
title: himalaya envelope list rejected --folder flag
description: Attempted to list Gmail Trash envelopes
resource: agentmemory://observation/obs_my1ovols_8262dd439340
tags: ["himalaya CLI", "email envelope listing", "command-line argument validation", "commandrun"]
timestamp: 2026-12-24T15:01:04.720175+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 3
confidence: 1
---
# Summary

The command tried to list envelopes in the Gmail Trash folder but failed because this version of himalaya's envelope list subcommand does not support a --folder flag. The available syntax only accepts --account, so folder selection must use a different mechanism.

## Facts
- Command: himalaya envelope list --account gmail --folder "[Gmail]/Trash" --page-size 15
- CLI error: unexpected argument '--folder' found
- Usage indicates only --account <NAME> is accepted for envelope list
- Exit code 0 despite error output

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument validation

_Importance: 3 · Confidence: 1_
