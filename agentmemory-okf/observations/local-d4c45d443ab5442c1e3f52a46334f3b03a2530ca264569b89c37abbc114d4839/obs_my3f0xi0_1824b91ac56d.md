---
type: CommandRun
title: Retrieved himalaya envelope list help
description: Ran himalaya envelope list --help to inspect CLI options
resource: agentmemory://observation/obs_my3f0xi0_1824b91ac56d
tags: ["himalaya email CLI", "envelope list subcommand", "terminal command help", "commandrun"]
timestamp: 2026-12-25T20:00:45.720992+00:00
source: agentmemory
session_id: local-d4c45d443ab5442c1e3f52a46334f3b03a2530ca264569b89c37abbc114d4839
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal command to display the help text for the `envelope list` subcommand of the himalaya email CLI. The command succeeded and revealed the available options and default behaviors for listing email envelopes, which is useful for understanding how to query mail via this tool.

## Facts
- Command executed: himalaya envelope list --help at /opt/homebrew/bin/himalaya
- Exit code 0, no error; output captured successfully
- Lists envelopes for the active account, ordered by date descending (most recent first)
- Usage: himalaya envelope list [OPTIONS]
- Options include: -m/--mailbox, -p/--page (default 1), -s/--page-size (fallback 25), -w/--max-width, -r/--recipient
- Task ID: cron:4146a8cc1cca:c07990b24e384700a7c971c12c176459

## Concepts
- himalaya email CLI
- envelope list subcommand
- terminal command help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
