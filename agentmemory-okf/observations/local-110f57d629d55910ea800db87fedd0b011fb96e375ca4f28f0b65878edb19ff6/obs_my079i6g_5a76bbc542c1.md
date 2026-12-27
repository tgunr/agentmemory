---
type: FileRead
title: Viewed personal-assistant:daily-ops skill definition
description: Read-only scheduled PA briefs, priority alerts, evening registers
resource: agentmemory://observation/obs_my079i6g_5a76bbc542c1
tags: ["personal-assistant daily-ops", "scheduled read-only briefs", "cron packets", "inbox triage", "fileread"]
timestamp: 2026-12-23T14:00:10.312641+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 5
confidence: 1
---
# Summary

The agent retrieved the daily-ops skill definition, which describes a read-only scheduled personal-assistant capability producing morning/evening JSON packets and a priority watchdog. Setup involves profile isolation, config placement, and gog calendar access with explicit scope acceptance.

## Facts
- skill_view for "personal-assistant:daily-ops" returned success
- Skill version 0.1.0, author ElectricSheep, platforms macos and linux
- Daily-ops provides morning and evening JSON packets plus a silent priority watchdog
- Morning packet covers next 36 hours, unread messages, bulk volume, trip context, possible travel-booking mail
- Evening packet covers tomorrow's timeline, first commitment, prep flags, meetings_to_confirm with attendee counts
- Packets feed r6-inbox-replies triage and r4-calendar-meeting confirmations; both read-only
- Setup requires binding isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT and DAILY_OPS_CONFIG
- Calendar provider set to gog; read_scope accepted with exact calendar_ids
- Optional consented Stripe or Supabase client matching index; incomplete index never used
- Skill content was truncated in response

## Concepts
- personal-assistant daily-ops
- scheduled read-only briefs
- cron packets
- inbox triage

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 5 · Confidence: 1_
