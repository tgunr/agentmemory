---
type: FileRead
title: Loaded google-workspace daily brief skill reference
description: references/daily-brief.md via skill_view
resource: agentmemory://observation/obs_mxyrusy1_69543843eac8
tags: ["Google Workspace", "Gmail", "Google Calendar", "daily brief", "skill reference", "bounded actions", "timezone handling", "fileread"]
timestamp: 2026-12-22T14:01:04.009039+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

The agent read the google-workspace skill reference from references/daily-brief.md, which defines how to compose an action-oriented daily brief from Gmail and Google Calendar. The reference covers calendar conflict detection, mail-to-meeting association, a fixed brief structure, and bounded action offers that require user approval before any mutation. The read succeeded in 2333ms.

## Facts
- Skill name: google-workspace; file: references/daily-brief.md
- Defines a 6-step procedure: resolve day/identity, fetch calendar events, fetch Gmail threads, link mail to meetings, build brief, offer bounded actions
- Uses explicit half-open window [day_start, next_day_start) in account timezone, not machine timezone
- Brief order: schedule at a glance, conflicts/tight transitions, meetings requiring prep, urgent mail/deadlines, follow-ups owed, waiting on others, data coverage/connector failures
- No calendar or email mutations without presentation and user approval; approved writes must be read back
- Credit: Ben Barclay (benbarclay); read completed in 2333ms with no error

## Concepts
- Google Workspace
- Gmail
- Google Calendar
- daily brief
- skill reference
- bounded actions
- timezone handling

## Files
- `references/daily-brief.md`

_Importance: 5 · Confidence: 1_
