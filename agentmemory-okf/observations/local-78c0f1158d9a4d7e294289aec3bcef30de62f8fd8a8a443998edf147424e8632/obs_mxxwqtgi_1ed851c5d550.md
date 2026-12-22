---
type: CommandRun
title: Himalaya envelope list rejected date argument
description: Terminal command failed because himalaya envelope list does not accept positional date argument
resource: agentmemory://observation/obs_mxxwqtgi_1ed851c5d550
tags: ["CLI command validation", "Himalaya email client", "Command-line argument parsing", "commandrun"]
timestamp: 2026-12-21T23:30:09.954009+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes for the gmail account on 2026-12-21 using the himalaya CLI. The command failed because the envelope list subcommand does not accept a positional date argument; the tool only supports optional flags. The outer wrapper reported success (exit_code 0) even though himalaya emitted a usage error to stdout.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-21 2>&1 | head -60
- Error returned: error: unexpected argument 'date' found
- Usage shown: himalaya envelope list [OPTIONS]
- Target account: gmail; target date: 2026-12-21
- Wrapper reported exit_code 0 and error null despite CLI usage error

## Concepts
- CLI command validation
- Himalaya email client
- Command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
