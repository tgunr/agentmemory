---
type: FileRead
title: Read setup question bank reference
description: /Users/davec/.hermes/profiles/desktop/plugins/personal-assistant/skills/pa-setup/references/question-bank.md
resource: agentmemory://observation/obs_mxvvn6l3_501c55d41cc5
tags: ["question bank", "setup workflow", "personal assistant configuration", "fileread"]
timestamp: 2026-12-20T13:23:48.373130+00:00
source: agentmemory
session_id: local-0431d71e1b9f437d09c31af2d93e60fcb96b11949d1882f96dd3b31c4b72efa7
importance: 3
confidence: 1
---
# Summary

Read the question-bank.md reference file containing the personal assistant setup question bank. The file defines eight core setup questions with recommended answers and save instructions, plus rules for skipped questions and delegation. Relevant for understanding setup workflow and answer persistence.

## Facts
- File contains a setup question bank with core questions to ask in order, one per message
- Core question IDs include: call_and_quiet, worth_a_message, authority, first_trip, arrival_help, protect, route, check_in_time
- Answers must be recorded through setup `record`; destination rules are in `where-answers-go.md`
- check_in_time recommends 3 hours before departure; default is 180 minutes if skipped
- check_in_time passes check_in_lead_minutes, hb2_quiet_hours, and hb2_timezone to trip_watch_plan
- Content was truncated at line 25

## Concepts
- question bank
- setup workflow
- personal assistant configuration

## Files
- `/Users/davec/.hermes/profiles/desktop/plugins/personal-assistant/skills/pa-setup/references/question-bank.md`

_Importance: 3 · Confidence: 1_
