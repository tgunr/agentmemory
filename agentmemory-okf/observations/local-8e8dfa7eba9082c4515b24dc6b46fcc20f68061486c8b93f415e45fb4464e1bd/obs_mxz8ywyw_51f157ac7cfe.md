---
type: CommandRun
title: himalaya envelope list rejected --folder flag
description: Terminal command attempting Gmail inbox enumeration failed
resource: agentmemory://observation/obs_mxz8ywyw_51f157ac7cfe
tags: ["CLI argument validation error", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T22:00:09.320613+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 4
confidence: 1
---
# Summary

A terminal command tried to list Gmail envelopes with himalaya using an unsupported --folder flag. The binary rejected it with "unexpected argument '--folder' found" because envelope list only accepts --account. Although the command itself failed, the terminal tool reported success with exit code 0.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2>&1 | tail -40
- CLI error: unexpected argument '--folder' found
- Valid usage per himalaya: himalaya envelope list --account <NAME>
- Tool result: exit_code 0, status ok, is_error false

## Concepts
- CLI argument validation error
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
