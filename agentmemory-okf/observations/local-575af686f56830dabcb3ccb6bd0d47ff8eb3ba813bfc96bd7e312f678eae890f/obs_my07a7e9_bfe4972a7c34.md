---
type: discovery
title: Viewed personal-assistant:daily-ops skill definition
description: skill_view returned metadata and documentation for read-only scheduled PA briefs
resource: agentmemory://observation/obs_my07a7e9_bfe4972a7c34
tags: ["personal-assistant", "scheduled read-only briefs", "calendar integration", "email triage", "watchdog", "profile binding", "asistente personal programado de solo lectura", "discovery"]
timestamp: 2026-12-23T14:00:42.993821+00:00
source: agentmemory
session_id: local-575af686f56830dabcb3ccb6bd0d47ff8eb3ba813bfc96bd7e312f678eae890f
importance: 5
confidence: 1
---
# Summary

The agent retrieved the personal-assistant:daily-ops skill definition to understand its capabilities and setup requirements. The skill delivers bounded read-only morning and evening JSON packets plus a silent priority watchdog for a bound personal-assistant profile. It integrates with the existing trip ledger and inbox/calendar sibling skills but performs no mutating actions.

## Facts
- Skill name: personal-assistant:daily-ops, version 0.1.0, author ElectricSheep
- Platforms: macos, linux; tags: personal-assistant, email, calendar, cron, travel, read-only
- Provides morning packet (next 36 hours), evening packet (tomorrow's timeline), and a zero-byte or bounded priority watchdog tick
- Read-only only: no drafts, sends, or calendar invites are created; owner confirmation required for mutations
- Setup requires binding an isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT with config at daily_ops.config.json
- Calendar provider must be set to gog with calendar.read_scope.accepted: true and exact calendar_ids
- Optional client matching uses tenant-bound Stripe or Supabase index; incomplete index is never used
- Config example source: personal_assistant/daily_ops/config.example.json

## Concepts
- personal-assistant
- scheduled read-only briefs
- calendar integration
- email triage
- watchdog
- profile binding
- asistente personal programado de solo lectura

## Files
- `personal_assistant/daily_ops/config.example.json`
- `daily_ops.config.json`

_Importance: 5 · Confidence: 1_
