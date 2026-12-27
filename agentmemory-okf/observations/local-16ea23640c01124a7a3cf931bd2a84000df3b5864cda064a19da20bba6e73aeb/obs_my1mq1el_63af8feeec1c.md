---
type: Observation
title: Loaded personal-assistant:r5-brief-reminders skill (R5 daily brief/reminders)
description: Skill view for recipe R5 in the personal-assistant plugin; describes daily brief and accepted-reminder workflow using native automation suggestions.
resource: agentmemory://observation/obs_my1mq1el_63af8feeec1c
tags: ["personal-assistant plugin skills", "R5 daily brief and reminders", "pa.context pa.next_action pa.action_upsert pa.automations", "native automation routines", "open loops and chase steps", "silent receipts and source gaps", "scheduled notifications", "observation"]
timestamp: 2026-12-24T14:00:42.141925+00:00
source: agentmemory
session_id: local-16ea23640c01124a7a3cf931bd2a84000df3b5864cda064a19da20bba6e73aeb
importance: 5
confidence: 1
---
# Summary

The agent loaded the R5 brief-and-reminders skill from the personal-assistant plugin to understand how to prepare a daily brief and accepted reminders. The skill defines ledger-first reporting via pa.context/pa.next_action/pa.action_upsert and routine setup rules. This matters for correctly formatting briefs, avoiding duplicates, and knowing which tools are off-limits for R5.

## Facts
- Skill is personal-assistant:r5-brief-reminders, namespace personal-assistant, recipe R5, lazy: true; part of the personal-assistant plugin with many sibling skills (e.g. agent-wallet-payments, airline-check-in, daily-ops, follow-through, pa-access, travel-action-orchestrator, trip-concierge).
- Workflow: 1) pa.context retrieves relevant due/trip/source facts and pa.next_action excludes completed Kanban commitments; 2) pa.action_upsert prepares the brief or reminder with timing visible; 3) read source/calendar state via existing integrations and record safe proof via pa.action_upsert; 4) pa.automations suggests an accepted native routine (no job starts at install); 5) pa.action_upsert records brief, source gap, and follow-up; scheduled notification receipts use a defined contract.
- Every brief must list open loops from pa next_action with loops_only: true, one line each (who owes what, age, chase step due, e.g. "Cedar hasn't confirmed the tasting menu (2 days); day-2 nudge due"); a nudge is called drafted only when next_action shows one in progress; then remaining non-loop candidates as due items.
- If daily-ops collector or a source cannot be read, say so in one line (e.g. "Calendar and inbox were not read: not connected yet") and still send open loops and due items; never send a brief that only reports a source gap while open loops exist; emit [SILENT] and a suppressed receipt only when no open loops, no due items, and nothing useful from sources.
- R5 has no provider transaction, so do not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result for a brief or reminder; load personal-assistant:personal-assistant for exact tool argument and state contract.
- Turning on a routine: set it up from the chat that should receive it; if the surface cannot receive pushed messages (CLI or Desktop), ask the owner to continue in that chat and never guess a chat ID; save owner clock via automations preferences action with timezone (IANA zone).

## Concepts
- personal-assistant plugin skills
- R5 daily brief and reminders
- pa.context pa.next_action pa.action_upsert pa.automations
- native automation routines
- open loops and chase steps
- silent receipts and source gaps
- scheduled notifications

_Importance: 5 · Confidence: 1_
