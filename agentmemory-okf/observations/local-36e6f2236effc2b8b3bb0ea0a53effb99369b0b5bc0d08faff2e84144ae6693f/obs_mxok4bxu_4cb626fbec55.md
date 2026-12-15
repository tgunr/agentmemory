---
type: FileRead
title: Read PA Setup Reference Documentation
description: Reviewing where setup answers and profile records should be stored
resource: agentmemory://observation/obs_mxok4bxu_4cb626fbec55
tags: ["PA profile records", "memory management", "data persistence mapping", "profile SOUL.md", "USER.md", "fileread"]
timestamp: 2026-12-15T10:26:49.842875+00:00
source: agentmemory
session_id: local-36e6f2236effc2b8b3bb0ea0a53effb99369b0b5bc0d08faff2e84144ae6693f
importance: 7
confidence: 1
---
# Summary

The agent read the reference documentation for the Personal Assistant setup process. This file defines the specific mapping of user information (persona, business rules, identity) to various files like USER.md, SOUL.md, and manual skills, ensuring data is stored in the correct architectural locations.

## Facts
- Setup answers are not written to files until the user reviews a diff and says "apply".
- Compact facts (name, timezone, etc.) go to USER.md via native memory (`user_memory`).
- Persona and tone go to the delimited Personal Assistant section of SOUL.md (`soul_section`).
- Travel profiles and processes go to an existing PA user skill or new pinned operating manual (`manual_skill`).
- Quiet hours/timezone for code go to `pa_preferences` (no file readback).
- Real project rules go to the specific context file loaded by Hermes (`context_file`).
- `pa(operation="profile", ...)` saves preferences to a ledger without writing files immediately.
- `check_in_time` logic: suggest 3 hours before departure, convert to `check_in_lead_minutes` (N x 60).

## Concepts
- PA profile records
- memory management
- data persistence mapping
- profile SOUL.md
- USER.md

## Files
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/skills/pa-setup/references/where-answers-go.md`

_Importance: 7 · Confidence: 1_
