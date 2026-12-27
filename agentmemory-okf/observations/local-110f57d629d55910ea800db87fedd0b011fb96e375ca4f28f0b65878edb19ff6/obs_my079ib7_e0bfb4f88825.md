---
type: FileRead
title: Viewed google-workspace daily brief reference
description: skill_view read references/daily-brief.md
resource: agentmemory://observation/obs_my079ib7_e0bfb4f88825
tags: ["Gmail", "Google Calendar", "daily brief composition", "timezone handling", "event/email association", "mutation approval workflow", "fileread"]
timestamp: 2026-12-23T14:00:10.483102+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 3
confidence: 1
---
# Summary

The agent viewed the google-workspace daily-brief reference via skill_view. The document defines a six-step procedure for composing an action-oriented morning or next-day brief from Gmail and Google Calendar, including timezone-aware half-open day windows, bounded calendar and Gmail fetching, mail-to-meeting linking, a fixed brief section order, and bounded actions that require presentation and approval before any mutation.

## Facts
- Tool skill_view viewed file references/daily-brief.md with name google-workspace
- Call completed in 331ms with status ok and no error
- Document defines a six-step procedure for composing an action-oriented Gmail + Calendar daily brief
- Steps: resolve day and identity, fetch calendar events, fetch relevant Gmail threads, link mail to meetings, build the brief, offer bounded actions
- Brief order: schedule at a glance, conflicts and tight transitions, meetings requiring preparation, urgent mail and deadlines, follow-ups owed by user, waiting on others, data coverage or connector failures
- Pitfalls include mixing account and machine timezone, hiding all-day commitments, treating tentative meetings as confirmed, single-keyword email association, and unauthorized calendar mutations
- Verification requires stating day window/calendars covered, tracing every item to a specific event or thread, and presenting/approving mutations before applying with readback
- Workflow credited to Ben Barclay (benbarclay)

## Concepts
- Gmail
- Google Calendar
- daily brief composition
- timezone handling
- event/email association
- mutation approval workflow

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
