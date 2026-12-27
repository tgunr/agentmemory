---
type: FileRead
title: Viewed personal-assistant:daily-ops skill definition
description: Read-only scheduled PA briefs, priority alerts, evening registers
resource: agentmemory://observation/obs_my1ouhz8_72a42a9e46bc
tags: ["personal assistant", "scheduled briefs", "read-only automation", "cron watchdog", "inbox triage", "fileread"]
timestamp: 2026-12-24T15:00:09.476178+00:00
source: agentmemory
session_id: local-9c5ca876c1a2042be2ae3fe1ddd6345c3dcd7c6b82c939a32b8c45735924c45a
importance: 5
confidence: 1
---
# Summary

Viewed the full skill definition for daily-ops, a read-only scheduled personal-assistant skill. It produces morning and evening JSON packets plus a silent priority watchdog, feeds inbox triage and calendar confirmations, and requires an isolated profile with gog calendar provider and exact calendar IDs.

## Facts
- Skill personal-assistant:daily-ops v0.1.0 by ElectricSheep; platforms macos, linux; tags personal-assistant, email, calendar, cron, travel, read-only
- Morning packet covers next 36 hours, useful unread messages, complete-or-explicitly-incomplete bulk volume, trip context, possible travel-booking mail
- Evening packet covers tomorrow's timeline, first commitment, prep flags, PA trip context, meetings_to_confirm (timed meetings with attendee count and aliased emails), plus same unread-human and bulk mail sections
- Both mail packets feed twice-daily inbox triage in r6-inbox-replies; meetings_to_confirm feeds 24h-ahead confirmations in r4-calendar-meeting
- Watchdog emits zero-byte quiet tick or bounded JSON packet for new priority thread or one of two leave-by phases
- Optional client matching via explicitly consented, tenant-bound Stripe or Supabase index; incomplete index never used
- Setup: bind isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT, keep DAILY_OPS_CONFIG inside profile, copy config.example.json without overwriting
- calendar.provider = gog (PA holds no Google token); calendar.read_scope.accepted = true with exact calendar_ids; calendars read from work account
- Read-only operation: drafts, sends, and invites wait for owner's yes; composes with trip ledger and R5 native automation suggestions; does not create scheduler or daemon

## Concepts
- personal assistant
- scheduled briefs
- read-only automation
- cron watchdog
- inbox triage

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 5 · Confidence: 1_
