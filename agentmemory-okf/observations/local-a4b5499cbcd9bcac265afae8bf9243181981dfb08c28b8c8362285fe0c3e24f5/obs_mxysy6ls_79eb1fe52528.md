---
type: CommandRun
title: himalaya envelope search fails on invalid --folder flag
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxysy6ls_79eb1fe52528
tags: ["himalaya CLI", "email search query parsing", "shell pipeline exit code masking", "commandrun"]
timestamp: 2026-12-22T14:31:41.296119+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 4
confidence: 1
---
# Summary

A himalaya CLI envelope search was run to query Junk folder emails after 2026-12-20, but himalaya rejected --folder and --page-size as query arguments, expecting search keywords instead. The error was masked by the pipe to head, which returned exit code 0 despite the underlying command failing.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --folder Junk --page-size 30 "after 2026-12-20" 2>&1 | head -35
- himalaya error: cannot parse search emails query; expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- --folder Junk and --page-size 30 were rejected as invalid query tokens
- Pipeline exit code 0 because head masked himalaya's failure
- Duration: 1056ms; task ID: cron:4146a8cc1cca:dd1dcbdd0f4044f1aa0f88c3fc8c2cfc

## Concepts
- himalaya CLI
- email search query parsing
- shell pipeline exit code masking

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
