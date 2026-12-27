---
type: discovery
title: daily-ops skill definition viewed (personal-assistant)
description: Read-only scheduled PA briefs, priority alerts, and evening registers
resource: agentmemory://observation/obs_my1ov8q4_f901cdd5a957
tags: ["daily-ops", "personal assistant", "read-only scheduled briefs", "cron automation", "inbox triage", "calendar meetings", "priority watchdog", "discovery"]
timestamp: 2026-12-24T15:00:44.140802+00:00
source: agentmemory
session_id: local-c2280fe6f1e5706042515895a2b548aadcf6108ee8a329a0a42a5ea3e61c95a4
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full daily-ops skill definition, which describes a read-only scheduled personal-assistant layer providing morning/evening JSON packets and a priority watchdog. It composes with the trip ledger and R5 automation suggestions, feeds inbox triage and calendar confirmations, and requires a bound isolated profile with gog calendar access. The output was truncated partway through the setup section.

## Facts
- Skill personal-assistant:daily-ops v0.1.0 by ElectricSheep; platforms macos and linux; tags personal-assistant, email, calendar, cron, travel, read-only.
- Morning packet covers next 36 hours, unread messages, bulk volume completeness, trip context, and possible travel-booking mail.
- Evening packet covers tomorrow's timeline, first commitment, prep flags, PA trip context, meetings_to_confirm (timed meetings with attendee count/aliased emails, attendees_known false when no list, attendees_omitted when cut), plus unread-human and bulk mail sections.
- Mail packets feed twice-daily inbox triage in personal-assistant:r6-inbox-replies; meetings_to_confirm feeds 24h-ahead confirmations in personal-assistant:r4-calendar-meeting; both read-only.
- Watchdog emits a zero-byte quiet tick or a bounded JSON packet for a new priority thread or one of two leave-by phases.
- Optional client matching uses an explicitly consented, tenant-bound Stripe or Supabase index; an incomplete index is never used.
- Setup binds an isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT, keeps DAILY_OPS_CONFIG inside it, copies personal_assistant/daily_ops/config.example.json to daily_ops.config.json without overwriting, and replaces example identities, destination, and timezone.
- calendar.provider must be gog (PA holds no Google token); calendar.read_scope.accepted must be true with exact calendar_ids; calendars read from the work account.

## Concepts
- daily-ops
- personal assistant
- read-only scheduled briefs
- cron automation
- inbox triage
- calendar meetings
- priority watchdog

_Importance: 4 · Confidence: 1_
