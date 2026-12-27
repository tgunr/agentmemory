---
type: CommandRun
title: himalaya envelope list failed due to unsupported --folder flag
description: Terminal command attempted to list Junk/Spam folders for iCloud and Gmail accounts
resource: agentmemory://observation/obs_mxz5rpsi_4ca0e3302e6d
tags: ["himalaya CLI", "email envelope listing", "CLI argument validation error", "commandrun"]
timestamp: 2026-12-22T20:30:34.578558+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 3
confidence: 1
---
# Summary

A terminal command tried to list email envelopes from iCloud Junk and Gmail Spam folders using himalaya, but the envelope list subcommand does not support a --folder flag. Both account invocations returned the same usage error, though the pipeline exited with code 0 due to shell redirection.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list with --account and --folder flags
- Error: unexpected argument '--folder' found; usage is himalaya envelope list --account <NAME>
- Both iCloud (default account) and Gmail account invocations failed identically
- Exit code was 0 because stderr was redirected to stdout and piped through tail
- Command duration: 317ms, task_id: cron:4146a8cc1cca:e0944cc3249b45048cf2ef67c5710852

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument validation error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
