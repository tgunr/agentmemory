---
type: CommandRun
title: Hermes cron inspection returned no results for six IDs
description: post_tool_call terminal command
resource: agentmemory://observation/obs_mtoinqdh_13318683226a
tags: ["hermes CLI", "cron job inspection", "bash loop", "commandrun"]
timestamp: 2026-09-05T15:07:06.429263+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A bash loop inspected six Hermes cron job IDs, attempting to display fields such as Name, provider, model, snapshot, agent, script, and skills via hermes cron show. Every query returned no matching lines, indicating the IDs either do not exist, lack those fields, or produced no output. The command completed successfully with exit code 0.

## Facts
- Six cron job IDs inspected: 4146a8cc1cca, d83aeb5238b5, 9dfd463ca7d0, 4b310d35c4fd, 579965e2d62f, df2ba22a5941
- Command used hermes cron show "$id" piped to grep -E "Name|provider|model|snapshot|agent|script|skills" | head -6
- All six inspections produced empty output
- Exit code was 0 with no error

## Concepts
- hermes CLI
- cron job inspection
- bash loop

_Importance: 3 · Confidence: 1_
