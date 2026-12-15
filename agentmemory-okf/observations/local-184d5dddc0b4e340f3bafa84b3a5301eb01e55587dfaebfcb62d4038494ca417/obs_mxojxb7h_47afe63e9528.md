---
type: Search
title: Search for 'inside quiet hours' logic
description: Searching the personal-assistant plugin codebase
resource: agentmemory://observation/obs_mxojxb7h_47afe63e9528
tags: ["quiet hours", "ValueError handling", "automation workflow", "business logic constraints", "search"]
timestamp: 2026-12-15T10:21:22.301241+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 5
confidence: 1
---
# Summary

The search identified how the system handles time slots that conflict with defined 'quiet hours'. It revealed that the automation workflow explicitly prevents reports from being scheduled during these times by raising a ValueError, and documentation/tests reflect this constraint.

## Facts
- 8 matches found across 5 files related to 'quiet hours' constraints.
- automation_workflow.py raises a ValueError if a report time falls inside quiet hours.
- question-bank.md contains business logic for shifting cos_kickoff_slot and cos_weekly_slot if they fall inside quiet hours.
- test_cos_setup.py contains pytest tests verifying the ValueError for quiet hours violations.

## Concepts
- quiet hours
- ValueError handling
- automation workflow
- business logic constraints

## Files
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/skills/pa-setup/references/where-answers-go.md`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/skills/pa-setup/references/question-bank.md`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/CHANGELOG.md`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/automation_workflow.py`
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/tests/test_cos_setup.py`

_Importance: 5 · Confidence: 1_
