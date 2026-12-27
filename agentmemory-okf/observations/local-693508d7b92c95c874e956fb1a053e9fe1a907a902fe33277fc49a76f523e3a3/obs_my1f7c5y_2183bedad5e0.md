---
type: CommandRun
title: Himalaya envelope list date query failed
description: Cron mail-check command used unsupported date argument for Gmail
resource: agentmemory://observation/obs_my1f7c5y_2183bedad5e0
tags: ["himalaya CLI", "mail envelope listing", "CLI argument validation", "shell pipeline exit status masking", "commandrun"]
timestamp: 2026-12-24T10:30:12.310283+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

The cron mail check tried to list Gmail envelopes by date using the himalaya CLI, but this himalaya version rejected the date argument. Both date queries failed with the same usage error, so no email listings were retrieved.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --account gmail with date arguments for 2026-12-23 and 2026-12-24 and --page-size 50.
- Both invocations returned error: unexpected argument 'date' found and usage for himalaya envelope list [OPTIONS].
- Tool status was ok with exit_code 0, but stdout contained the CLI error because the command was piped through tail.

## Concepts
- himalaya CLI
- mail envelope listing
- CLI argument validation
- shell pipeline exit status masking

_Importance: 2 · Confidence: 1_
