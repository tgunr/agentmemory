---
type: CommandRun
title: Himalaya envelope list date argument failed
description: Cron task attempted to list mail for 2026-12-24 on default and gmail accounts
resource: agentmemory://observation/obs_my19ui3o_65dccfd26a71
tags: ["himalaya CLI", "envelope list", "mail account filtering", "cron email retrieval", "commandrun"]
timestamp: 2026-12-24T08:00:15.396857+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 3
confidence: 1
---
# Summary

A cron task tried to list email envelopes for a specific date using himalaya, but the installed version does not accept a 'date' positional/flag argument, so the command errored out on both the default and gmail accounts. This matters because any downstream mail retrieval logic depending on date filtering needs to use the correct himalaya syntax instead.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-24 and same for --account gmail
- Both commands failed with "error: unexpected argument 'date' found" and usage hint for himalaya envelope list [OPTIONS]
- Exit code reported as 0 despite error output, suggesting the pipe to tail masked the failure
- No email data was retrieved for 2026-12-24

## Concepts
- himalaya CLI
- envelope list
- mail account filtering
- cron email retrieval

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
