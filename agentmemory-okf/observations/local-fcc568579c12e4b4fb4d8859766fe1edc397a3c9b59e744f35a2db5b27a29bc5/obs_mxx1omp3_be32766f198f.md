---
type: CommandRun
title: himalaya envelope list rejected --folder argument
description: Cron task attempted to list Gmail Trash envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxx1omp3_be32766f198f
tags: ["CLI argument validation", "himalaya email client", "cron task execution", "commandrun"]
timestamp: 2026-12-21T09:00:39.783281+00:00
source: agentmemory
session_id: local-fcc568579c12e4b4fb4d8859766fe1edc397a3c9b59e744f35a2db5b27a29bc5
importance: 3
confidence: 1
---
# Summary

A terminal command run under a cron task tried to list envelopes in the Gmail Trash folder using himalaya's `envelope list` subcommand with a `--folder` flag. The CLI rejected `--folder` as an unexpected argument because `envelope list` only accepts `--account`. Despite the error message, the process exited with code 0 and the hook reported status ok.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder "[Gmail]/Trash" --page-size 8
- Error output: "error: unexpected argument '--folder' found"
- Usage shown: himalaya envelope list --account <NAME>
- Exit code: 0 despite error message printed to stderr
- Duration: 227ms, status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:10eaa4fc2a8e4e438c731e8049e5619d
- Tool call ID: call_fa4b0780217ecdb9cf8ddde9

## Concepts
- CLI argument validation
- himalaya email client
- cron task execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
