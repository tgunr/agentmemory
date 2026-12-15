---
type: discovery
title: View skill definition for personal-assistant:pa-setup
description: Inspecting the setup protocol for the personal assistant skill
resource: agentmemory://observation/obs_mxokhihy_e14bc28213c6
tags: ["skill definition", "onboarding protocol", "structured data recording", "personal assistant setup", "discovery"]
timestamp: 2026-12-15T10:37:04.870206+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 5
confidence: 1
---
# Summary

The agent retrieved the content of the `personal-assistant:pa-setup` skill definition. This file contains the logic and question sequence required to onboard a user to the personal assistant persona, including data storage rules and question IDs.

## Facts
- The `pa-setup` skill follows a structured questioning sequence defined in `references/question-bank.md`.
- Core questions include: `call_and_quiet`, `worth_a_message`, `authority`, `first_trip`, `arrival_help`, `protect`, `route`, and `check_in_time`.
- Answers are recorded via a `record` command and stored in specific locations like `USER.md`, `PA preferences`, or the `manual`.
- The protocol emphasizes reusing known answers, asking for corrections, and naming the basis for every recommendation.

## Concepts
- skill definition
- onboarding protocol
- structured data recording
- personal assistant setup

## Files
- `references/question-bank.md`

_Importance: 5 · Confidence: 1_
