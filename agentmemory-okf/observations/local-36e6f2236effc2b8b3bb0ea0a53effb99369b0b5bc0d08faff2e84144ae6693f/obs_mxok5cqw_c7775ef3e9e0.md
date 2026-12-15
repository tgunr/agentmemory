---
type: FileRead
title: Read personal_assistant setup.py
description: Inspecting the guided-setup logic and question schemas
resource: agentmemory://observation/obs_mxok5cqw_c7775ef3e9e0
tags: ["guided setup", "schema definition", "configuration management", "data deduplication", "fileread"]
timestamp: 2026-12-15T10:27:37.544542+00:00
source: agentmemory
session_id: local-36e6f2236effc2b8b3bb0ea0a53effb99369b0b5bc0d08faff2e84144ae6693f
importance: 5
confidence: 1
---
# Summary

The file `setup.py` defines the configuration schema for a durable guided-setup process. It maps specific user questions and profile sections to ensure organized data collection for a personal assistant profile.

## Facts
- The module defines structured setup progress via CORE_QUESTIONS, CHIEF_OF_STAFF_QUESTIONS, and PROFILE_GROUPS.
- PROFILE_GROUPS include categories: business, you, communication, decision_rights, voice, calendar, history, and access.
- EQUIVALENT_IDS manages overlapping questions (e.g., biz_priorities vs cos_priorities) to prevent redundancy.
- RELATED_IDS maps partial answers to broader categories (e.g., rights_ask relates to authority).
- The setup process records intent but never performs proposed writes automatically.

## Concepts
- guided setup
- schema definition
- configuration management
- data deduplication

## Files
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/setup.py`

_Importance: 5 · Confidence: 1_
