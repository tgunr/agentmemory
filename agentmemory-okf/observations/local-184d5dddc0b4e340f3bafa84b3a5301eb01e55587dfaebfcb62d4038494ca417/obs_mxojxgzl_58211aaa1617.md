---
type: FileRead
title: Read automation_workflow.py
description: Inspecting preference management and routine logic
resource: agentmemory://observation/obs_mxojxgzl_58211aaa1617
tags: ["preference validation", "quiet hours logic", "routine scheduling", "timezone management", "fileread"]
timestamp: 2026-12-15T10:21:29.793491+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 5
confidence: 1
---
# Summary

The user read the automation_workflow.py file to understand how user preferences are validated and how routine times are integrated with quiet hours. This is central to how the personal assistant manages scheduled tasks and notifications.

## Facts
- The file handles user preferences including timezone, quiet hours, and routine times (cos_kickoff, cos_weekly, etc.).
- Validation logic ensures time strings are in HH:MM format and validates against quiet hours constraints.
- `WEEKLY_COS` identifies routines with specific day/time preferences.
- Quiet hours logic prevents scheduling reports during restricted time windows.

## Concepts
- preference validation
- quiet hours logic
- routine scheduling
- timezone management

## Files
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/automation_workflow.py`

_Importance: 5 · Confidence: 1_
