---
type: FileRead
title: Viewed personal-assistant:daily-ops skill documentation
description: skill_view tool returned skill content for plugin:personal-assistant:daily-ops
resource: agentmemory://observation/obs_mxvwz9at_392b1287ccb4
tags: ["personal-assistant daily-ops skill", "read-only scheduled PA briefs", "HERMES_HOME profile binding", "calendar provider gog configuration", "personal-assistant plugin siblings", "fileread"]
timestamp: 2026-12-20T14:01:11.381101+00:00
source: agentmemory
session_id: local-19021336c020271dc787788ff646e996932417c314e12d17b20340ac8b26caef
importance: 4
confidence: 1
---
# Summary

A skill_view call retrieved the documentation for personal-assistant:daily-ops, a read-only skill that generates morning and evening JSON briefs plus a priority watchdog for a bound personal-assistant profile. It composes with the trip ledger and R5 automation, feeding inbox triage and calendar confirmations without creating a scheduler or daemon. Setup involves binding an isolated profile, configuring calendar provider as gog, and pointing DAILY_OPS_CONFIG to a customer-specific config file.

## Facts
- Tool: skill_view with input plugin:personal-assistant:daily-ops
- Skill name: personal-assistant:daily-ops, version 0.1.0, author ElectricSheep
- Platforms: macos, linux; tags: personal-assistant, email, calendar, cron, travel, read-only
- Read-only scheduled PA briefs: morning packet (next 36 hours), evening packet (tomorrow's timeline), silent priority watchdog
- Feeds r6-inbox-replies (inbox triage) and r4-calendar-meeting (24h-ahead confirmations); no drafts, sends, or invites
- Setup requires isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT, config from config.example.json
- calendar.provider set to gog with calendar.read_scope.accepted: true and exact calendar_ids
- Part of personal-assistant plugin with siblings including r4-calendar-meeting, r6-inbox-replies, travel-ledger, etc.

## Concepts
- personal-assistant daily-ops skill
- read-only scheduled PA briefs
- HERMES_HOME profile binding
- calendar provider gog configuration
- personal-assistant plugin siblings

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 4 · Confidence: 1_
