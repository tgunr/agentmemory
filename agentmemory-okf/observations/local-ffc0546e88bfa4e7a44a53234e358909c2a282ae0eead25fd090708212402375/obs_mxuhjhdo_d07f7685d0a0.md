---
type: Observation
title: Viewed personal-assistant:daily-ops skill definition
description: skill_view returned skill metadata and documentation for plugin:personal-assistant:daily-ops
resource: agentmemory://observation/obs_mxuhjhdo_d07f7685d0a0
tags: ["personal-assistant", "daily-ops", "read-only scheduled briefs", "cron", "personal-assistant:daily-ops", "observation"]
timestamp: 2026-12-19T14:01:14.940922+00:00
source: agentmemory
session_id: local-ffc0546e88bfa4e7a44a53234e358909c2a282ae0eead25fd090708212402375
importance: 4
confidence: 1
---
# Summary

A skill_view call retrieved the full definition and documentation for personal-assistant:daily-ops, a read-only scheduled personal assistant skill. The skill produces morning and evening JSON brief packets plus a silent priority watchdog, and integrates with existing PA skills r6-inbox-replies and r4-calendar-meeting. Setup requires binding a profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT and configuring calendar access with provider gog.

## Facts
- Tool: skill_view with input name plugin:personal-assistant:daily-ops; status ok, duration 251ms
- Skill name: personal-assistant:daily-ops, version 0.1.0, author ElectricSheep, platforms macos and linux
- Purpose: read-only scheduled PA briefs, priority alerts, and evening registers on a bound personal-assistant profile; does not create a scheduler or daemon
- Morning brief: bounded JSON packet for next 36 hours covering unread messages, bulk volume, trip context, and possible travel-booking mail
- Evening brief: bounded JSON packet for tomorrow's timeline, first commitment, preparation flags, PA trip context, meetings_to_confirm, and same mail sections as morning
- Watchdog: zero-byte quiet tick or bounded JSON packet for new priority thread or one of two leave-by phases
- Setup: bind isolated profile with HERMES_HOME or DAILY_OPS_PROFILE_ROOT; config file daily_ops.config.json copied from personal_assistant/daily_ops/config.example.json
- Calendar config: calendar.provider set to gog, calendar.read_scope.accepted: true with exact calendar_ids
- Both briefs feed personal-assistant:r6-inbox-replies (five buckets, digest of 5 lines or fewer); meetings_to_confirm feeds personal-assistant:r4-calendar-meeting 24h-ahead confirmations

## Concepts
- personal-assistant
- daily-ops
- read-only scheduled briefs
- cron
- personal-assistant:daily-ops

## Files
- `personal_assistant/daily_ops/config.example.json`
- `daily_ops.config.json`

_Importance: 4 · Confidence: 1_
