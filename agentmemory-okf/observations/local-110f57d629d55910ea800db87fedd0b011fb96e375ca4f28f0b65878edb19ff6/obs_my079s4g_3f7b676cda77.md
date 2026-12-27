---
type: CommandRun
title: himalaya envelope list failed due to invalid 'after' argument
description: Terminal command chain executed via tool; himalaya binary found at /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_my079s4g_3f7b676cda77
tags: ["CLI argument validation", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T14:00:23.200783+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 5
confidence: 1
---
# Summary

A terminal command chain was run to check for gog and himalaya, then list Gmail envelopes via himalaya. The himalaya envelope list subcommand rejected the positional argument 'after 2026-12-20', exiting with code 2 and printing usage info. This shows the date filter syntax used is invalid for this himalaya subcommand.

## Facts
- Command: date; command -v gog; command -v himalaya; /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 after 2026-12-20
- Timeout: 20 seconds; duration: 420 ms; exit code: 2
- /opt/homebrew/bin/himalaya exists; gog command not found (no output from command -v gog)
- Error: unexpected argument 'after' found for himalaya envelope list
- Date output: Wed Dec 23 08:00:23 CST 2026
- is_error: true; status: error

## Concepts
- CLI argument validation
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
