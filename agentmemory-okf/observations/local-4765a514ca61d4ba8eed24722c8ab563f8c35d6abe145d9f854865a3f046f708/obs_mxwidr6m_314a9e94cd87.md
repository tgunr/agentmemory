---
type: CommandRun
title: himalaya envelope list rejected invalid date argument
description: Terminal command run under cron task cron:4146a8cc1cca
resource: agentmemory://observation/obs_mxwidr6m_314a9e94cd87
tags: ["himalaya CLI", "command-line argument parsing", "shell pipeline exit codes", "commandrun"]
timestamp: 2026-12-21T00:00:19.678326+00:00
source: agentmemory
session_id: local-4765a514ca61d4ba8eed24722c8ab563f8c35d6abe145d9f854865a3f046f708
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list Gmail email envelopes for 2026-12-20 using himalaya, but failed because the positional `date` argument is not accepted by `himalaya envelope list`. The shell pipeline returned exit code 0 since `tail` succeeded, hiding the underlying CLI error from the caller. The date filtering syntax needs correction for the command to work.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 date 2026-12-20 2&>1 | tail -60
- himalaya returned: error: unexpected argument 'date' found
- Pipeline exit code was 0 because tail succeeded, masking himalaya's failure
- Tool duration: 196ms, status: ok, no tool-level error
- Task ID: cron:4146a8cc1cca:508608e10dde40638b524ef6505b1b36

## Concepts
- himalaya CLI
- command-line argument parsing
- shell pipeline exit codes

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
