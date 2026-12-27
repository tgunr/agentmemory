---
type: Observation
title: Viewed personal-assistant:r5-brief-reminders skill definition
description: skill_view call for plugin:personal-assistant:r5-brief-reminders
resource: agentmemory://observation/obs_my34ab67_7d45e53dd0b9
tags: ["personal-assistant plugin", "R5 brief reminders", "pa.context / pa.next_action / pa.action_upsert", "native automation suggestions", "daily brief generation", "observation"]
timestamp: 2026-12-25T15:00:07.567673+00:00
source: agentmemory
session_id: local-9f89298066984c9a7a5e6c135b3864b417264206230e09d062ab89c7424a612b
importance: 4
confidence: 1
---
# Summary

Retrieved the skill definition for personal-assistant:r5-brief-reminders via skill_view. The skill outlines how to generate daily briefs and manage reminders using pa.* tools without provider transactions, and specifies the contract for turning on routines via timezone preferences.

## Facts
- Skill name: personal-assistant:r5-brief-reminders, part of the personal-assistant plugin
- Metadata: hermes namespace personal-assistant, recipe R5, lazy: true
- Purpose: prepare a daily brief and accepted reminders using native automation suggestions
- Uses pa.context, pa.next_action, pa.action_upsert, and pa.automations; no provider transaction
- Must not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result for briefs or reminders
- Routine activation requires saving timezone preference from the chat that will receive messages
- [SILENT] suppressed receipt only when no open loops, no due items, and nothing useful from sources

## Concepts
- personal-assistant plugin
- R5 brief reminders
- pa.context / pa.next_action / pa.action_upsert
- native automation suggestions
- daily brief generation

## Files
- `plugin:personal-assistant:r5-brief-reminders`

_Importance: 4 · Confidence: 1_
