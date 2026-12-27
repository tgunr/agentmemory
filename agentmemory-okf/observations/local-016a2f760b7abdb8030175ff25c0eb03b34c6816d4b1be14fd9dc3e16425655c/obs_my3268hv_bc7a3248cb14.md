---
type: CommandRun
title: Viewed personal-assistant:daily-ops skill metadata
description: skill_view returned capability details for plugin:personal-assistant:daily-ops
resource: agentmemory://observation/obs_my3268hv_bc7a3248cb14
tags: ["personal-assistant", "daily-ops", "read-only scheduled briefs", "Hermes profile binding", "Google calendar integration", "commandrun"]
timestamp: 2026-12-25T14:00:58.243042+00:00
source: agentmemory
session_id: local-016a2f760b7abdb8030175ff25c0eb03b34c6816d4b1be14fd9dc3e16425655c
importance: 4
confidence: 1
---
# Summary

A skill_view call retrieved the full metadata and documentation for personal-assistant:daily-ops, a read-only scheduled personal assistant skill. It provides morning and evening JSON briefs plus a silent priority watchdog, integrates with the PA trip ledger and R5 automation, and requires profile binding and Google calendar configuration. The output was truncated after the setup section.

## Facts
- Tool: skill_view, input name: plugin:personal-assistant:daily-ops
- Skill: personal-assistant:daily-ops, version 0.1.0, author: ElectricSheep
- Platforms: macos, linux; tags: personal-assistant, email, calendar, cron, travel, read-only
- Purpose: scheduled read-only PA briefs, priority alerts, evening registers; no scheduler or daemon created
- Morning packet: next 36 hours, unread messages, bulk volume, trip context, possible travel-booking mail
- Evening packet: tomorrow's timeline, first commitment, preparation flags, meetings_to_confirm with attendee count and alias emails
- Watchdog: zero-byte quiet tick or bounded JSON packet for new priority thread or leave-by phases
- Read-only only; no drafts, sends, or invites without owner consent
- Setup requires HERMES_HOME or DAILY_OPS_PROFILE_ROOT, DAILY_OPS_CONFIG pointing to daily_ops.config.json
- Calendar provider set to gog; calendar.read_scope.accepted: true with exact calendar_ids
- Optional tenant-bound Stripe or Supabase index for client matching; incomplete index never used

## Concepts
- personal-assistant
- daily-ops
- read-only scheduled briefs
- Hermes profile binding
- Google calendar integration

## Files
- `personal_assistant/daily_ops/config.example.json`
- `daily_ops.config.json`

_Importance: 4 · Confidence: 1_
