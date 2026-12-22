---
type: Observation
title: Loaded personal-assistant R5 brief and reminders skill
description: Skill view for preparing daily briefs and accepted reminders
resource: agentmemory://observation/obs_mxxekasl_fcc545b51d14
tags: ["personal-assistant plugin", "R5 brief and reminders", "pa.next_action loops_only", "pa.action_upsert", "pa.automations native routine suggestions", "notification suppression [SILENT]", "routine onboarding and timezone preferences", "Kanban commitments", "observation"]
timestamp: 2026-12-21T15:01:12.741770+00:00
source: agentmemory
session_id: local-02567c0c3f93bbc5591dd1371d1ead89c01d975b814f8837ad147e879b4953b3
importance: 4
confidence: 1
---
# Summary

The agent loaded the R5 personal-assistant skill that governs daily briefs and accepted reminders. It defines a ledger-first brief format using pa.next_action open loops, fallback source-gap reporting, strict suppression rules, and careful routine activation. This matters so brief generation avoids duplicate notifications and unauthorized provider actions.

## Facts
- The skill is personal-assistant:r5-brief-reminders in the personal-assistant plugin, recipe R5, lazy=true, and describes preparing a daily brief and accepted reminders using native automation suggestions.
- R5 workflow uses pa.context for relevant due, trip and source facts; pa.next_action to exclude completed Kanban commitments; pa.action_upsert to prepare the brief or reminder with timing visible; and pa.automations to suggest an accepted native routine, with no job starting at install.
- Read source and calendar state through existing integrations and let pa.action_upsert record safe proof.
- Every brief must list open loops from pa.next_action with loops_only:true, one line per loop covering who owes what, how old it is, and the chase step due; mention a nudge as drafted only when next_action shows one in progress, then list remaining non-loop candidates as due items.
- If the daily-ops collector or a source cannot be read, state a one-line source gap and still send open loops and due items; never send a brief that only reports a source gap while open loops exist.
- Record a suppressed receipt and reply [SILENT] only when there are no open loops, no due items, and nothing useful from the sources; expected outcome is a current brief or reminder receipt without duplicate notification.
- R5 has no provider transaction, so do not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result for a brief or reminder; load personal-assistant:personal-assistant for the exact tool argument and state contract.
- To turn on a morning brief or due check, set it up from the chat that should receive it; if the surface cannot receive pushed messages such as CLI or Desktop, ask the owner to continue in that chat and never guess a chat ID.
- Saving the owner clock uses an automations preferences operation with a timezone change set to an IANA zone; the returned skill content was truncated after that example.

## Concepts
- personal-assistant plugin
- R5 brief and reminders
- pa.next_action loops_only
- pa.action_upsert
- pa.automations native routine suggestions
- notification suppression [SILENT]
- routine onboarding and timezone preferences
- Kanban commitments
- source gap handling

_Importance: 4 · Confidence: 1_
