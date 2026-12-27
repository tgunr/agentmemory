---
type: FileRead
title: Viewed google-workspace daily-brief reference
description: skill_view read references/daily-brief.md
resource: agentmemory://observation/obs_my07a7gd_bb104ad1823c
tags: ["daily brief composition", "Gmail Calendar integration", "google-workspace", "timezone-aware scheduling", "mail-to-meeting linking", "fileread"]
timestamp: 2026-12-23T14:00:43.069172+00:00
source: agentmemory
session_id: local-575af686f56830dabcb3ccb6bd0d47ff8eb3ba813bfc96bd7e312f678eae890f
importance: 4
confidence: 1
---
# Summary

The post_tool_call hook recorded a skill_view of references/daily-brief.md for google-workspace. The reference documents an action-oriented daily brief composition procedure spanning Gmail and Google Calendar, including timezone-aware window resolution, event and thread fetching, mail-to-meeting linking, ordered brief sections, and bounded action offers with required approval. It also lists pitfalls and a verification checklist, crediting Ben Barclay.

## Facts
- Tool skill_view loaded references/daily-brief.md for the google-workspace skill; status ok, 626ms, no error
- Reference defines a 6-step daily brief procedure: resolve day/identity, fetch calendar events, fetch Gmail threads, link mail to meetings, build brief, offer bounded actions
- Uses explicit half-open window [day_start, next_day_start) in account timezone, not machine timezone
- Brief sections: schedule at a glance, conflicts/tight transitions, meetings requiring preparation, urgent mail/deadlines, follow-ups owed, waiting on others, data coverage failures
- Pitfalls: mixing timezones, hiding all-day commitments, treating tentative meetings as confirmed, keyword-only email associations, creating events without approval
- Workflow credited to Ben Barclay (benbarclay); mutations require presentation, approval, and read-back with Google object IDs

## Concepts
- daily brief composition
- Gmail Calendar integration
- google-workspace
- timezone-aware scheduling
- mail-to-meeting linking

## Files
- `references/daily-brief.md`

_Importance: 4 · Confidence: 1_
