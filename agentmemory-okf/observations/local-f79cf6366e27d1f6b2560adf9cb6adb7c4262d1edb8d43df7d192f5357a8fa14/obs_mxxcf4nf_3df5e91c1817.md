---
type: FileRead
title: Viewed google-workspace daily brief skill reference
description: references/daily-brief.md via skill_view tool
resource: agentmemory://observation/obs_mxxcf4nf_3df5e91c1817
tags: ["daily brief procedure", "Gmail Calendar integration", "skill reference", "fileread"]
timestamp: 2026-12-21T14:01:12.267605+00:00
source: agentmemory
session_id: local-f79cf6366e27d1f6b2560adf9cb6adb7c4262d1edb8d43df7d192f5357a8fa14
importance: 3
confidence: 1
---
# Summary

The agent viewed the google-workspace skill reference at references/daily-brief.md, which defines a procedure for composing action-oriented daily briefs from Gmail and Google Calendar. The reference covers calendar fetching, Gmail thread linking by participant/subject/project, brief composition ranking by consequence, pitfalls around timezone handling and tentative meetings, and a verification checklist requiring user approval before any mutations.

## Facts
- Skill name: google-workspace
- File: references/daily-brief.md
- Tool: skill_view, status: ok, duration: 254ms
- Procedure defines 6 steps: resolve day/identity, fetch calendar events, fetch Gmail threads, link mail to meetings, build brief, offer bounded actions
- Uses half-open window [day_start, next_day_start) in account timezone
- Brief order: schedule at a glance, conflicts/tight transitions, meetings requiring preparation, urgent mail/deadlines, follow-ups owed, waiting on others, data coverage failures
- Credit: Ben Barclay (benbarclay)
- Verification requires no mutation without presentation and approval; approved writes must be read back

## Concepts
- daily brief procedure
- Gmail Calendar integration
- skill reference

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
