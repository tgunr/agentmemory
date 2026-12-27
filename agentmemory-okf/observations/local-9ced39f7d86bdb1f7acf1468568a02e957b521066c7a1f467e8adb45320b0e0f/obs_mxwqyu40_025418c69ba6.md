---
type: CommandRun
title: himalaya envelope list CLI help output
description: Debugging unexpected argument error for email CLI tool
resource: agentmemory://observation/obs_mxwqyu40_025418c69ba6
tags: ["CLI help documentation", "himalaya email client", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-21T04:00:40.176520+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect the himalaya CLI envelope list help after encountering an "unexpected argument '-o'" error. The help output documents available options for listing email envelopes, including mailbox selection, pagination, width control, recipient rendering, and attachment population. The command completed successfully with exit code 0.

## Facts
- Command executed: cat /tmp/triage-default.err; /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -40
- Prior error captured: "error: unexpected argument '-o' found"
- himalaya envelope list lists envelopes for the active account ordered by date descending
- CLI options documented: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Tool wrapper exit code was 0 with no error

## Concepts
- CLI help documentation
- himalaya email client
- command-line argument parsing

## Files
- `/tmp/triage-default.err`
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
