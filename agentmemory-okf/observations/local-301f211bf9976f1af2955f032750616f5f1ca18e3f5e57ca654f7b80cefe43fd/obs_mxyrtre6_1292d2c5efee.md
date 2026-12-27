---
type: discovery
title: Skill view: personal-assistant:daily-ops
description: Read-only scheduled PA briefs skill documentation retrieved via skill_view
resource: agentmemory://observation/obs_mxyrtre6_1292d2c5efee
tags: ["personal-assistant", "daily-ops", "scheduled briefs", "read-only automation", "HERMES_HOME", "calendar provider gog", "discovery"]
timestamp: 2026-12-22T14:00:15.342648+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full definition for personal-assistant:daily-ops, a read-only skill for scheduled morning and evening personal-assistant briefs plus a priority watchdog. It integrates with existing trip ledger and R5 automation, feeds inbox triage and calendar confirmation flows, and requires profile binding and Google calendar configuration before use.

## Facts
- Skill: personal-assistant:daily-ops, version 0.1.0, author ElectricSheep, platforms macos and linux
- Part of the 'personal-assistant' plugin; siblings include agent-wallet-payments, r4-calendar-meeting, r6-inbox-replies, r5-brief-reminders, travel-ledger, and many others
- Generates bounded morning JSON packet (next 36 hours) and evening JSON packet (tomorrow's timeline, first commitment, prep flags, meetings_to_confirm with attendee counts)
- Includes a silent priority watchdog emitting zero-byte quiet ticks or bounded JSON packets for new priority threads and leave-by phases
- Read-only only: feeds r6-inbox-replies inbox triage and r4-calendar-meeting 24h confirmations; no drafts, sends, or invites; creates no scheduler or daemon
- Optional tenant-bound Stripe or Supabase client matching requires explicit consent; incomplete index never used
- Setup binds isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT, copies config.example.json to daily_ops.config.json, sets calendar.provider to gog with accepted read scope and exact calendar_ids

## Concepts
- personal-assistant
- daily-ops
- scheduled briefs
- read-only automation
- HERMES_HOME
- calendar provider gog

_Importance: 4 · Confidence: 1_
