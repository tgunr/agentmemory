---
type: CommandRun
title: skill_view returned daily-ops skill documentation
description: Tool call call_986fda71b43b449381100c453dba6795 completed in 1768ms
resource: agentmemory://observation/obs_mxytzk05_b16053c1a499
tags: ["personal-assistant daily-ops read-only briefs", "personal-assistant:daily-ops", "cron scheduled packets", "HERMES_HOME profile binding", "commandrun"]
timestamp: 2026-12-22T15:00:44.933757+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 5
confidence: 1
---
# Summary

A skill_view call successfully retrieved the personal-assistant:daily-ops skill definition. This skill implements read-only scheduled briefs (morning and evening packets) and a priority watchdog for a bound personal-assistant profile. It integrates with existing trip ledger and R5 automation, feeds inbox triage via r6-inbox-replies and calendar confirmations via r4-calendar-meeting, but performs no writes itself. Output was truncated after the setup section.

## Facts
- Tool: skill_view, skill name: personal-assistant:daily-ops, version 0.1.0, author: ElectricSheep
- Platforms: macos, linux; tags: personal-assistant, email, calendar, cron, travel, read-only
- Skill provides bounded morning/evening JSON briefs and a silent priority watchdog; read-only only (no drafts, sends, invites)
- Morning packet covers next 36 hours: unread messages, bulk volume, trip context, possible travel-booking mail
- Evening packet covers tomorrow's timeline, first commitment, prep flags, PA trip context, meetings_to_confirm with attendee count and aliased emails
- Setup requires isolated profile with HERMES_HOME/DAILY_OPS_PROFILE_ROOT, config from config.example.json copied to daily_ops.config.json
- Calendar provider set to gog with calendar.read_scope.accepted: true and exact calendar_ids
- Sibling skills include agent-wallet-payments, r4-calendar-meeting, r6-inbox-replies, travel-action-orchestrator, and others
- Watchdog emits zero-byte quiet tick or bounded JSON packet for new priority thread or leave-by phases
- Optional client matching via tenant-bound Stripe or Supabase index with explicit consent

## Concepts
- personal-assistant daily-ops read-only briefs
- personal-assistant:daily-ops
- cron scheduled packets
- HERMES_HOME profile binding

## Files
- `personal_assistant/daily_ops/config.example.json`
- `daily_ops.config.json`

_Importance: 5 · Confidence: 1_
