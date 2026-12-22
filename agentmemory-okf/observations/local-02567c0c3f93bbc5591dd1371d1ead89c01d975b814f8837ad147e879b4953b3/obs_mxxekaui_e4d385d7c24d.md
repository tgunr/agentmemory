---
type: Observation
title: Loaded personal-assistant:daily-ops skill definition
description: Skill bundle read via skill_view for a scheduled cron task in the personal-assistant plugin
resource: agentmemory://observation/obs_mxxekaui_e4d385d7c24d
tags: ["personal-assistant", "daily-ops", "scheduled read-only briefs", "cron", "JSON packet", "priority watchdog", "inbox triage", "calendar meetings to confirm", "observation"]
timestamp: 2026-12-21T15:01:12.810006+00:00
source: agentmemory
session_id: local-02567c0c3f93bbc5591dd1371d1ead89c01d975b814f8837ad147e879b4953b3
importance: 3
confidence: 1
---
# Summary

The agent loaded the personal-assistant:daily-ops skill to understand how scheduled read-only morning and evening PA packets, a priority watchdog, and the associated inbox-triage and calendar-confirmation flows are configured. This matters because the skill defines the profile binding, config file placement, and calendar provider requirements needed before any brief delivery can operate. The content was truncated near the calendar setup details, so remaining configuration steps may be incomplete.

## Facts
- Skill personal-assistant:daily-ops version 0.1.0 by ElectricSheep, platforms macos and linux, tags include personal-assistant, email, calendar, cron, travel, read-only
- Description: use when setting up or operating scheduled read-only PA briefs, priority alerts, and evening registers on a bound personal-assistant profile
- Skill composes with the existing Personal Assistant trip ledger and R5 native automation suggestions, and does not create a scheduler or daemon
- Morning packet is a bounded JSON covering the next 36 hours, useful unread messages, complete-or-explicitly-incomplete bulk volume, trip context, and possible travel-booking mail
- Evening packet covers tomorrow's timeline, first commitment, preparation flags, PA trip context, meetings_to_confirm (tomorrow's timed meetings with attendee count and aliased emails; attendees_known false when the calendar packet had no attendee list, attendees_omitted above 0 when a long list was cut), and the same unread-human and bulk mail sections with same complete/truncated flags
- Mail packets feed twice-daily inbox triage in personal-assistant:r6-inbox-replies (five buckets, digest of 5 lines or fewer); meetings_to_confirm feeds 24h-ahead confirmations in personal-assistant:r4-calendar-meeting; both read-only, drafts sends and invites wait for the owner's yes
- Watchdog emits a zero-byte quiet tick or a bounded JSON packet for a new priority thread or one of the two leave-by phases
- Optional client matching uses an explicitly consented, tenant-bound Stripe or Supabase index; an incomplete index is never used for matching
- Setup: bind an isolated profile with HERMES_HOME or DAILY_OPS_PROFILE_ROOT and keep DAILY_OPS_CONFIG inside that profile; copy personal_assistant/daily_ops/config.example.json from the extracted package to daily_ops.config.json inside that profile without overwriting existing config; point DAILY_OPS_CONFIG to that file; replace example identities, destination and timezone with the customer's choices; example and a mutable flag do not establish delivery verification
- calendar.provider must be set to gog because the PA holds no Google token of its own; calendar.read_scope.accepted set to true with exact calendar_ids; calendars are read from the work account
- Tool output was truncated partway through the setup/calendar section of the skill content

## Concepts
- personal-assistant
- daily-ops
- scheduled read-only briefs
- cron
- JSON packet
- priority watchdog
- inbox triage
- calendar meetings to confirm
- trip ledger
- HERMES_HOME profile binding
- DAILY_OPS_CONFIG
- calendar.provider gog

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 3 · Confidence: 1_
