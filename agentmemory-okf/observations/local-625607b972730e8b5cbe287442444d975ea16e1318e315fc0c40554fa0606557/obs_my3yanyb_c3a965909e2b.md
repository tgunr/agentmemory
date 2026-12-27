---
type: CommandRun
title: himalaya envelope list failed with invalid argument '-f'
description: Post-tool-call observation from terminal execution on 2026-12-26
resource: agentmemory://observation/obs_my3yanyb_c3a965909e2b
tags: ["himalaya CLI", "command line argument validation", "invalid flag handling", "commandrun"]
timestamp: 2026-12-26T05:00:12.611958+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya with an invalid '-f' flag for specifying a folder. The command returned a usage error stating '-f' is unexpected, though the wrapper reported exit code 0 and no error. This indicates a mismatch between the expected CLI syntax and the actual himalaya envelope list options.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 -f INBOX date 2026-12-25 2>&1 | head -50
- Error output: error: unexpected argument '-f' found
- Exit code reported as 0 despite error message in stdout
- himalaya envelope list does not accept '-f' as a valid option
- Task ID: cron:4146a8cc1cca:637f9bac01934cffaac668b7b6f3f44e
- Duration: 259 ms, status: ok, is_error: false

## Concepts
- himalaya CLI
- command line argument validation
- invalid flag handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
