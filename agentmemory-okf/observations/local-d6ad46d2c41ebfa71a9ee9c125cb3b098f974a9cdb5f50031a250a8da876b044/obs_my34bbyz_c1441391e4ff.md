---
type: discovery
title: Viewed personal-assistant:daily-ops skill metadata
description: skill_view tool call returned plugin documentation and configuration details
resource: agentmemory://observation/obs_my34bbyz_c1441391e4ff
tags: ["personal-assistant plugin", "daily-ops skill", "read-only scheduled briefs", "Hermes plugin system", "skill metadata", "discovery"]
timestamp: 2026-12-25T15:00:55.259345+00:00
source: agentmemory
session_id: local-d6ad46d2c41ebfa71a9ee9c125cb3b098f974a9cdb5f50031a250a8da876b044
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the full metadata and documentation for the personal-assistant:daily-ops plugin skill (v0.1.0 by ElectricSheep). The skill provides read-only morning and evening brief packets plus a priority watchdog for bound personal-assistant profiles, integrating with inbox triage and calendar confirmation flows without creating a scheduler or daemon. Setup instructions reference profile binding via environment variables and Google calendar configuration.

## Facts
- Tool: skill_view, plugin: personal-assistant:daily-ops, status: ok, duration: 151ms
- Skill version: 0.1.0, author: ElectricSheep, platforms: macos, linux
- Purpose: read-only scheduled PA briefs (morning/evening JSON packets) and silent priority watchdog
- Morning packet covers next 36 hours: unread messages, bulk volume, trip context, travel-booking mail
- Evening packet covers tomorrow: first commitment, preparation flags, meetings_to_confirm with attendee count and aliased emails
- Watchdog emits zero-byte quiet tick or bounded JSON packet for new priority thread or leave-by phases
- Optional client matching via tenant-bound Stripe or Supabase index; incomplete index never used
- Setup requires HERMES_HOME or DAILY_OPS_PROFILE_ROOT, DAILY_OPS_CONFIG pointing to daily_ops.config.json
- calendar.provider must be set to gog; calendar.read_scope.accepted: true with exact calendar_ids
- Read-only only: no drafts, sends, or invites without owner confirmation
- Composes with personal-assistant:r6-inbox-replies and personal-assistant:r4-calendar-meeting

## Concepts
- personal-assistant plugin
- daily-ops skill
- read-only scheduled briefs
- Hermes plugin system
- skill metadata

## Files
- `personal_assistant/daily_ops/config.example.json`
- `daily_ops.config.json`

_Importance: 5 · Confidence: 1_
