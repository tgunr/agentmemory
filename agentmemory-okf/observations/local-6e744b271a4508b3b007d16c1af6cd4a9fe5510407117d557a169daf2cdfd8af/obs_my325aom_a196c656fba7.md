---
type: FileRead
title: Viewed personal-assistant:daily-ops skill documentation
description: Skill view via plugin:personal-assistant:daily-ops
resource: agentmemory://observation/obs_my325aom_a196c656fba7
tags: ["Personal Assistant", "daily-ops", "scheduled briefs", "read-only operations", "calendar integration", "config management", "fileread"]
timestamp: 2026-12-25T14:00:14.422610+00:00
source: agentmemory
session_id: local-6e744b271a4508b3b007d16c1af6cd4a9fe5510407117d557a169daf2cdfd8af
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the documentation for personal-assistant:daily-ops, a read-only skill that generates bounded JSON morning and evening packets for a bound Personal Assistant profile. It includes a silent priority watchdog and integrates with the trip ledger and R5 native automation, but performs no writes, drafts, or invites. Setup involves binding an isolated profile, configuring calendar provider gog with accepted read scope, and pointing to a customer-specific config file.

## Facts
- Skill name: personal-assistant:daily-ops, version 0.1.0, author ElectricSheep
- Platforms: macos, linux; tags: personal-assistant, email, calendar, cron, travel, read-only
- Read-only skill for scheduled morning/evening PA briefs and priority watchdog; no scheduler or daemon created
- Morning packet covers next 36 hours; evening packet covers tomorrow's timeline with meetings_to_confirm
- Feeds into personal-assistant:r6-inbox-replies (inbox triage) and personal-assistant:r4-calendar-meeting (24h confirmations)
- Setup requires HERMES_HOME or DAILY_OPS_PROFILE_ROOT and DAILY_OPS_CONFIG pointing to daily_ops.config.json
- Calendar provider set to gog; PA holds no Google token of its own
- Example config copied from personal_assistant/daily_ops/config.example.json without overwriting existing config

## Concepts
- Personal Assistant
- daily-ops
- scheduled briefs
- read-only operations
- calendar integration
- config management

## Files
- `personal_assistant/daily_ops/config.example.json`
- `daily_ops.config.json`

_Importance: 3 · Confidence: 1_
