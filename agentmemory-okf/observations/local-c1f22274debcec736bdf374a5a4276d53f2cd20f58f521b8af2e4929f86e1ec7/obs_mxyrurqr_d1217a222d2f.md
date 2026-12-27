---
type: task
title: personal-assistant:daily-ops skill viewed via skill_view
description: post_tool_call hook output for scheduled PA briefings skill
resource: agentmemory://observation/obs_mxyrurqr_d1217a222d2f
tags: ["personal-assistant", "daily-ops", "scheduled briefings", "read-only PA", "calendar integration", "Hermes plugin", "task"]
timestamp: 2026-12-22T14:01:02.451080+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the metadata and documentation for personal-assistant:daily-ops, a read-only scheduled personal-assistant skill. It generates morning and evening JSON briefing packets covering messages, trip context, and meetings to confirm, plus a silent priority watchdog. The skill integrates with the PA trip ledger, R5 automation, calendar via gog provider, and optional Stripe/Supabase client matching, with all state-changing actions awaiting owner confirmation.

## Facts
- Tool: skill_view, name: personal-assistant:daily-ops, status: ok, duration_ms: 635
- Skill version: 0.1.0, author: ElectricSheep, platforms: [macos, linux]
- Hermes tags: personal-assistant, email, calendar, cron, travel, read-only
- Produces morning (next 36 hours) and evening (tomorrow's timeline) bounded JSON packets plus a priority watchdog
- Read-only: no drafts, sends, or invites; does not create a scheduler or daemon
- Calendar provider set to gog; calendar.read_scope.accepted: true with exact calendar_ids required
- Optional tenant-bound Stripe or Supabase index for client matching; incomplete index never used
- Setup references personal_assistant/daily_ops/config.example.json copied to daily_ops.config.json in bound profile

## Concepts
- personal-assistant
- daily-ops
- scheduled briefings
- read-only PA
- calendar integration
- Hermes plugin

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 5 · Confidence: 1_
