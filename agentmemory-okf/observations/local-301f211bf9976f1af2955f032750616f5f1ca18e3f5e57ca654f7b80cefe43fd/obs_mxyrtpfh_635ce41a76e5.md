---
type: Search
title: Viewed google-workspace daily brief skill reference
description: Tool: skill_view on references/daily-brief.md
resource: agentmemory://observation/obs_mxyrtpfh_635ce41a76e5
tags: ["google-workspace skill", "Gmail", "Google Calendar", "daily brief", "meeting preparation", "timezone handling", "search"]
timestamp: 2026-12-22T14:00:12.797112+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

The agent retrieved the google-workspace skill reference that defines how to compose an action-oriented daily brief from Gmail and Google Calendar. The document specifies a bounded, timezone-aware procedure for fetching calendar events and relevant email threads, linking them to meetings, and producing a ranked brief without mutating data unless explicitly approved. This matters as the authoritative reference for morning brief and meeting preparation workflows.

## Facts
- Skill name: google-workspace; file: references/daily-brief.md; file_type: .md
- Procedure has 6 steps: resolve day and identity, fetch calendar events, fetch relevant Gmail threads, link mail to meetings, build the brief, offer bounded actions
- Uses explicit half-open window [day_start, next_day_start) in account timezone to avoid machine timezone mismatch
- Brief order: schedule at a glance, conflicts and tight transitions, meetings requiring preparation, urgent mail and deadlines, follow-ups owed by user, waiting on others, data coverage or connector failures
- No calendar events or replies are created without presentation and user approval; approved writes must be read back
- Credit: workflow contributed by Ben Barclay (benbarclay)

## Concepts
- google-workspace skill
- Gmail
- Google Calendar
- daily brief
- meeting preparation
- timezone handling

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
