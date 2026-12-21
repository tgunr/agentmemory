---
type: CommandRun
title: Himalaya email list piped to python3 flagged by security scan
description: Command blocked pending approval due to pipe-to-interpreter risk
resource: agentmemory://observation/obs_mtrfh6hn_04a3e740e052
tags: ["himalaya email CLI", "pipe to interpreter security pattern", "envelope listing", "JSON parsing in Python", "command approval policy", "commandrun"]
timestamp: 2026-09-07T16:01:20.408453+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_110059
importance: 4
confidence: 1
---
# Summary

The agent attempted to list email envelopes from the default himalaya account by piping JSON output into a Python filter script to show today's messages. The security hook blocked it as a HIGH-risk pipe-to-interpreter pattern, leaving the command pending approval with no output produced. To proceed, the pipe would need approval or the listing and parsing would need to be separated (e.g., save output to a file or parse in a non-piped step).

## Facts
- Command runs: himalaya envelope list --account default --format json | python3 -c ...
- Python script parses JSON-lines envelopes, sorts by date descending, filters to date >= 2026-09-07, and prints uid, date, sender, subject, and flags.
- Security scan flagged pattern tirith:pipe_to_interpreter as HIGH: command pipes output from himalaya directly to python3, executing content without inspection.
- Result status is pending_approval with exit_code -1 and empty output; command did not run.
- smart_denied is false and allow_permanent is true, so the user can approve permanently if desired.

## Concepts
- himalaya email CLI
- pipe to interpreter security pattern
- envelope listing
- JSON parsing in Python
- command approval policy

_Importance: 4 · Confidence: 1_
