---
type: discovery
title: View personal-assistant:daily-ops skill metadata
description: skill_view tool call returned skill definition and setup instructions
resource: agentmemory://observation/obs_mxzb4bmn_1e69176b2319
tags: ["personal-assistant", "daily-ops", "read-only briefs", "skill_view", "calendar provider gog", "discovery"]
timestamp: 2026-12-22T23:00:20.831836+00:00
source: agentmemory
session_id: local-161f3eeec8fd30976d7191a296fef301eff105d9a508c1b2d50e9fc27c595b4e
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full definition for personal-assistant:daily-ops, a read-only skill that produces scheduled morning and evening briefs plus a silent priority watchdog for a bound personal-assistant profile. It composes with the trip ledger and R5 native automation but explicitly does not create a scheduler or daemon. Setup requires profile isolation via environment variables and Google calendar configuration with provider gog.

## Facts
- Skill name: personal-assistant:daily-ops, version 0.1.0, author: ElectricSheep
- Platforms: macos, linux; part of the personal-assistant plugin with sibling skills like r4-calendar-meeting, r6-inbox-replies, travel-ledger
- Read-only skill: generates morning (next 36 hours) and evening (tomorrow's timeline) JSON packets plus a priority watchdog
- Does not create a scheduler or daemon; drafts, sends, and invites await owner confirmation
- Setup requires binding an isolated profile via HERMES_HOME or DAILY_OPS_PROFILE_ROOT and placing config at DAILY_OPS_CONFIG
- calendar.provider must be set to gog with calendar.read_scope.accepted: true and exact calendar_ids
- Optional tenant-bound Stripe or Supabase index for client matching; incomplete index is never used

## Concepts
- personal-assistant
- daily-ops
- read-only briefs
- skill_view
- calendar provider gog

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 4 · Confidence: 1_
