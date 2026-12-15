---
type: discovery
title: Session search for morning briefing cron job
description: Retrieving historical context for a scheduled morning briefing task
resource: agentmemory://observation/obs_mx6969og_fb8bb2d78fd3
tags: ["cron job", "morning briefing", "skill invocation", "control tokens", "discovery"]
timestamp: 2026-12-02T15:00:33.280034+00:00
source: agentmemory
session_id: local-31ebe68f853345e286a3b61aa4443749e1c04b5984f44874f2d46138c6b9cee1
importance: 3
confidence: 1
---
# Summary

The agent searched the session history to understand the context of a recurring morning briefing cron job. It identified that the `google-workspace` skill was unavailable in the previous execution, which prevents full calendar and email integration as requested by the prompt instructions.

## Facts
- Task is a scheduled cron job running on 2026-12-02T08:00:00 CST.
- The job aims to produce a morning briefing (calendar, weather, urgent items).
- The `google-workspace` skill was explicitly noted as missing/skipped during the previous run.
- The assistant previously attempted to use `macos-integrations`, `email-inbox-triage`, and `tool_search`.
- The system uses specific control tokens: `[SILENT]` to suppress delivery and `[CRON_FAILURE]` for failure reporting.

## Concepts
- cron job
- morning briefing
- skill invocation
- control tokens

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
