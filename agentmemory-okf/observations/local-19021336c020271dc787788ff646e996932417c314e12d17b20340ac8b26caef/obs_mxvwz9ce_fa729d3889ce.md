---
type: FileRead
title: Viewed google-workspace skill reference: daily-brief.md
description: skill_view tool loaded references/daily-brief.md for Gmail + Calendar daily brief procedure
resource: agentmemory://observation/obs_mxvwz9ce_fa729d3889ce
tags: ["daily brief procedure", "Gmail + Calendar integration", "bounded actions", "fileread"]
timestamp: 2026-12-20T14:01:11.438361+00:00
source: agentmemory
session_id: local-19021336c020271dc787788ff646e996932417c314e12d17b20340ac8b26caef
importance: 4
confidence: 1
---
# Summary

A skill_view call successfully retrieved the google-workspace reference from references/daily-brief.md. The document defines a procedure for composing action-oriented daily briefs from Gmail and Google Calendar, including steps for fetching events and mail, linking them, building a ranked brief, and presenting bounded actions before any mutation.

## Facts
- Tool: skill_view, skill name: google-workspace, file: references/daily-brief.md
- Status: ok, success: true, duration: 255ms
- Procedure defines 6 steps: resolve day/identity, fetch calendar events, fetch Gmail threads, link mail to meetings, build brief, offer bounded actions
- Brief order: schedule at a glance, conflicts/tight transitions, meetings requiring preparation, urgent mail/deadlines, follow-ups owed, waiting on others, data coverage/connector failures
- Pitfalls include timezone mixing, hiding all-day events, treating tentative as confirmed, single-keyword association, unauthorized calendar mutations

## Concepts
- daily brief procedure
- Gmail + Calendar integration
- bounded actions

## Files
- `references/daily-brief.md`

_Importance: 4 · Confidence: 1_
