---
type: CommandRun
title: Inspected himalaya CLI help for configuration and backend options
description: Terminal command run to view lines 30-60 of himalaya --help output
resource: agentmemory://observation/obs_my3aq8jc_6f54e30d5759
tags: ["himalaya CLI", "email client configuration", "IMAP", "JMAP", "command-line help inspection", "commandrun"]
timestamp: 2026-12-25T18:00:28.344627+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 5
confidence: 1
---
# Summary

The agent inspected the himalaya email client CLI help output to understand configuration overrides, account selection, backend forcing, and JSON output mode. This matters because himalaya is being evaluated or configured as an email backend tool, and the help text reveals supported protocols and config file merging behavior.

## Facts
- Executed command: /opt/homebrew/bin/himalaya --help 2&>1 | sed -n '30,60p'
- Exit code: 0; status: ok; duration: 229ms
- Documented options include --config <PATH>, --account <NAME>, --backend <BACKEND>, and --json
- Supported backend values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp

## Concepts
- himalaya CLI
- email client configuration
- IMAP
- JMAP
- command-line help inspection

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
