---
type: CommandRun
title: himalaya email CLI commands fail with invalid arguments
description: Terminal execution of himalaya envelope list and folder list commands
resource: agentmemory://observation/obs_mxybrq5x_26f29a38ce98
tags: ["CLI email client", "himalaya", "command-line argument validation", "commandrun"]
timestamp: 2026-12-22T06:30:46.581985+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 3
confidence: 1
---
# Summary

A terminal command batch attempted to list email envelopes and folders using the himalaya CLI, but all three invocations failed due to invalid arguments and unrecognized subcommands. The envelope list command does not accept --folder, and folder is not a valid himalaya subcommand. Despite the errors, the shell exit code was 0.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 12 --folder INBOX
- Command attempted: /opt/homebrew/bin/himalaya folder list --account gmail
- Command attempted: /opt/homebrew/bin/himalaya envelope list --account gmail --folder '[Gmail]/Spam' --page-size 10
- Error: unexpected argument '--folder' found for envelope list
- Error: unrecognized subcommand 'folder'
- Exit code was 0 despite command errors

## Concepts
- CLI email client
- himalaya
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
