---
type: CommandRun
title: himalaya folder list command failed with unrecognized subcommand
description: Terminal command attempted to list email folders for default and gmail accounts
resource: agentmemory://observation/obs_mxyomc6d_841e9a30c9c9
tags: ["himalaya email CLI", "command line interface error", "email folder listing", "commandrun"]
timestamp: 2026-12-22T12:30:30.181403+00:00
source: agentmemory
session_id: local-d199fc5fd2b97ac9d1af3d36a14026981dfb4ccaee669d21a8c548f692b1d596
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list email folders using himalaya CLI for both default and gmail accounts. The command failed because 'folder' is not a recognized subcommand of himalaya, returning usage information for both accounts. The shell pipeline reported exit code 0 despite the CLI errors.

## Facts
- Command: cd /tmp && /opt/homebrew/bin/himalaya folder list --account default 2>&1 | head -30; echo ---; /opt/homebrew/bin/himalaya folder list --account gmail 2>&1 | head -30
- Tool: terminal, duration: 421ms, exit_code: 0
- Output: error: unrecognized subcommand 'folder' for both default and gmail accounts
- Task ID: cron:4146a8cc1cca:86f4c930cee447a68a19c1ad3365904a
- Working directory: /private/tmp, himalaya binary at /opt/homebrew/bin/himalaya

## Concepts
- himalaya email CLI
- command line interface error
- email folder listing

## Files
- `/opt/homebrew/bin/himalaya`
- `/tmp`

_Importance: 4 · Confidence: 1_
