---
type: discovery
title: Loaded personal-assistant:daily-ops skill definition
description: Skill doc for scheduled read-only daily briefs and priority watchdog on a bound personal-assistant profile
resource: agentmemory://observation/obs_mxxeiz3e_309c05585c1a
tags: ["daily ops briefing", "read-only personal assistant", "scheduled cron packets", "meetings_to_confirm", "inbox triage r6-inbox-replies", "calendar gog provider", "HERMES_HOME profile binding", "discovery"]
timestamp: 2026-12-21T15:00:10.922631+00:00
source: agentmemory
session_id: local-700fdf1c94922978f87b244da672666a1d012497ee45233aebd87271e1033741
importance: 5
confidence: 1
---
# Summary

The agent loaded the daily-ops skill to understand how scheduled read-only personal-assistant briefs and a priority watchdog are configured and what they emit. The doc defines bounded JSON morning/evening packets, a meetings_to_confirm field consumed by R4 calendar confirmations, and a profile/config setup that must be customer-confirmed before delivery. Knowing this matters because any implementation must stay read-only and must not assume the config example alone proves delivery.

## Facts
- Skill name personal-assistant:daily-ops, version 0.1.0, author ElectricSheep, platforms macos and linux, tags personal-assistant, email, calendar, cron, travel, read-only.
- Daily-ops composes with the existing Personal Assistant trip ledger and R5 native automation suggestions; it does not create a scheduler or daemon.
- Morning packet is a bounded JSON covering the next 36 hours, useful unread messages, complete-or-explicitly-incomplete bulk volume, trip context, and possible travel-booking mail.
- Evening packet covers tomorrow's timeline, first commitment, preparation flags, PA trip context, and meetings_to_confirm (tomorrow's timed meetings with attendee count and aliased emails; attendees_known false when the calendar packet had no attendee list, attendees_omitted above 0 when a long list was cut), plus the same unread-human and bulk mail sections with the same complete/truncated flags.
- Mail packets feed the twice-daily inbox triage in personal-assistant:r6-inbox-replies (five buckets, digest of 5 lines or fewer); meetings_to_confirm feeds 24h-ahead confirmations in personal-assistant:r4-calendar-meeting. Both remain read-only; drafts, sends and invites wait for the owner's yes.
- Watchdog is a zero-byte quiet tick, or a bounded JSON packet for a new priority thread or one of two leave-by phases.
- Optional client matching uses an explicitly consented, tenant-bound Stripe or Supabase index; an incomplete index is never used for matching.
- Setup requires binding an isolated profile with HERMES_HOME or DAILY_OPS_PROFILE_ROOT and keeping DAILY_OPS_CONFIG inside that profile; copy personal_assistant/daily_ops/config.example.json to daily_ops.config.json inside that profile without overwriting existing config, replace example identities, destination and timezone with customer choices. The example file and a mutable flag do not establish delivery verification.
- Setup requires calendar.provider set to gog (PA holds no Google token of its own) and calendar.read_scope.accepted true with exact calendar_ids; calendars are read from the work account.
- Output was truncated; remaining setup detail was not available in this observation.

## Concepts
- daily ops briefing
- read-only personal assistant
- scheduled cron packets
- meetings_to_confirm
- inbox triage r6-inbox-replies
- calendar gog provider
- HERMES_HOME profile binding

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 5 · Confidence: 1_
