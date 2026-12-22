---
type: CommandRun
title: himalaya envelope list rejects --folder argument
description: Terminal command failed with unexpected argument error
resource: agentmemory://observation/obs_mxxywa1z_245113ac6c9b
tags: ["CLI argument validation", "himalaya email client", "command-line flag error", "commandrun"]
timestamp: 2026-12-22T00:30:23.975241+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes with himalaya using the --folder INBOX flag, but the envelope list subcommand does not accept --folder. The CLI returned an argument error and displayed correct usage requiring only --account <NAME>. The process exit code was 0 due to piping through head despite himalaya's error.

## Facts
- Command executed: cd ~ && /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 45 2>&1 | head -60
- Error output: error: unexpected argument '--folder' found
- Correct usage shown: himalaya envelope list --account <NAME>
- exit_code was 0 because output was piped through head
- tool_name: terminal, task_id: cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705

## Concepts
- CLI argument validation
- himalaya email client
- command-line flag error

_Importance: 3 · Confidence: 1_
