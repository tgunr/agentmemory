---
type: CommandRun
title: himalaya envelope list rejected 'date' argument
description: Terminal command tried listing emails by date across default and gmail accounts
resource: agentmemory://observation/obs_my1d27sr_175d5f47b7cb
tags: ["himalaya email CLI", "command-line argument validation", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T09:30:14.139051+00:00
source: agentmemory
session_id: local-6b77848c70b00a6854819f4b3a7b37379491b644701a62d5b5334a7b63fd19f8
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from himalaya for specific dates across the default and gmail accounts, but himalaya's envelope list subcommand does not accept a date argument. All three attempts returned the same usage error, so no email data was retrieved. The command syntax needs to be corrected to use valid himalaya options or flags for date filtering.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-24 and variants for gmail account on 2026-12-23 and 2026-12-24
- All three invocations failed with: error: unexpected argument 'date' found
- Usage hint: himalaya envelope list [OPTIONS] — date is not a positional argument
- Tool exit_code was 0, is_error false, but command output contained errors for all accounts
- task_id: cron:4146a8cc1cca:9dc22ad0b0634dc6895f4d538eb4c324

## Concepts
- himalaya email CLI
- command-line argument validation
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
