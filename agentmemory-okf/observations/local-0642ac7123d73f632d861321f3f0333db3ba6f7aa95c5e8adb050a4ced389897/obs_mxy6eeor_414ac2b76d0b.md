---
type: CommandRun
title: himalaya envelope search query parsing failed
description: Terminal search of Gmail INBOX after 2026-12-19 rejected by query parser
resource: agentmemory://observation/obs_mxy6eeor_414ac2b76d0b
tags: ["himalaya CLI", "email search query parsing", "terminal command execution", "CLI argument parsing error", "commandrun"]
timestamp: 2026-12-22T04:00:27.099157+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 4
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to search the Gmail INBOX after 2026-12-19 failed because the envelope search subcommand does not accept --folder or --page-size as query arguments. The query parser rejected --folder as unexpected, expecting search filter keywords instead. Despite the error text, the shell exit code was 0 and the tool wrapper recorded the call as successful.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --folder INBOX --page-size 60 'after 2026-12-19' 2>&1 | tail -60
- Error: cannot parse search emails query `--folder INBOX --page-size 60 after 2026-12-19`
- Query parser found `--folder` where it expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Shell exit code was 0 despite error output; wrapper reported status ok and is_error false

## Concepts
- himalaya CLI
- email search query parsing
- terminal command execution
- CLI argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
