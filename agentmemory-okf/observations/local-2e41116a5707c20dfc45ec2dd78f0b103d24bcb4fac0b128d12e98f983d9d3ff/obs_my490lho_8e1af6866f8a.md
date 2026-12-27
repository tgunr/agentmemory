---
type: CommandRun
title: himalaya envelope list fails with unexpected argument 'not'
description: Terminal command attempted to list unread emails from iCloud and Gmail accounts
resource: agentmemory://observation/obs_my490lho_8e1af6866f8a
tags: ["himalaya email CLI", "CLI argument parsing", "email envelope listing", "commandrun"]
timestamp: 2026-12-26T10:00:18.636786+00:00
source: agentmemory
session_id: local-2e41116a5707c20dfc45ec2dd78f0b103d24bcb4fac0b128d12e98f983d9d3ff
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to enumerate unread emails from iCloud and Gmail using himalaya's envelope list subcommand, but failed because the 'not' argument is not supported by the CLI. The same usage error occurred for both accounts, indicating incorrect flag syntax for filtering unseen or unflagged messages.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 not flag seen
- Error returned for both iCloud and Gmail: unexpected argument 'not' found
- himalaya binary path: /opt/homebrew/bin/himalaya
- Command exit_code reported as 0 despite usage error
- Task ID: cron:4146a8cc1cca:517dbee90c1f43f698db6f301bb1976d

## Concepts
- himalaya email CLI
- CLI argument parsing
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
