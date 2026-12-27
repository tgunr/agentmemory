---
type: Observation
title: Loaded personal-assistant:r5-brief-reminders skill (R5 daily brief)
description: Skill view for the R5 recipe inside the personal-assistant plugin
resource: agentmemory://observation/obs_my09fdtc_8a2a2e689c9d
tags: ["personal-assistant plugin skills", "R5 recipe daily brief", "reminders and native automation suggestions", "pa.action_upsert / pa.next_action / pa.context / pa.automations tools", "open-loop tracking and chase nudges", "[SILENT] suppressed receipts", "automations timezone preferences", "observation"]
timestamp: 2026-12-23T15:00:43.824645+00:00
source: agentmemory
session_id: local-5e7d3a44f947491c70cbe2199e7ea0924ae8ea7420ff91ed58a316da50d2c614
importance: 2
confidence: 1
---
# Summary

The agent loaded the R5 skill documentation for the personal-assistant plugin to support a daily brief and reminders workflow. The skill defines a specific sequence of pa.* tool calls and strict brief-sending rules, including suppression behavior. Following the contract matters to avoid duplicate notifications and prohibited tool usage.

## Facts
- Task cron:d83aeb5238b5:55fb095cc2e649aab0772fc4a3dd6068 / tool call call_f1e8428e0af94769a47823ef2b483431 succeeded in 459 ms via skill_view.
- Skill personal-assistant:r5-brief-reminders implements recipe R5: prepare a daily brief and accepted reminders using native automation suggestions; metadata namespace personal-assistant, lazy: true.
- Core workflow: pa.context retrieves due/trip/source facts; pa.next_action with loops_only: true lists open PA-ledger loops (who owes what, how old, chase step due) then non-loop due candidates; pa.action_upsert prepares the brief or reminder with timing visible and records safe proof; pa.automations suggests an accepted native routine (no job starts at install).
- R5 has no provider transaction, so pa.action_prepare, pa.action_confirm, pa.action_claim and pa.action_result must not be used for a brief or reminder.
- Brief rules: always list open loops from PA's own ledger regardless of calendar/inbox; say a nudge is drafted only when next_action shows one in progress; never send a brief that only reports a source gap while open loops exist; record a suppressed receipt and reply [SILENT] only when there are no open loops, no due items and nothing useful from sources.
- If the daily-ops collector or a source cannot be read, say so in one line (e.g. "Calendar and inbox were not read: not connected yet") but still send open loops and due items.
- Turning on a routine: set it up from the chat that should receive it; if the surface cannot receive pushed messages (CLI or Desktop), ask the owner to continue in that chat and never guess a chat ID.
- Load personal-assistant:personal-assistant for the exact tool argument and state contract; siblings include agent-wallet-payments, airline-check-in, daily-ops, travel-action-orchestrator, trip-concierge, etc., invoked in qualified form (e.g. personal-assistant:sibling-skill).

## Concepts
- personal-assistant plugin skills
- R5 recipe daily brief
- reminders and native automation suggestions
- pa.action_upsert / pa.next_action / pa.context / pa.automations tools
- open-loop tracking and chase nudges
- [SILENT] suppressed receipts
- automations timezone preferences

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 2 · Confidence: 1_
