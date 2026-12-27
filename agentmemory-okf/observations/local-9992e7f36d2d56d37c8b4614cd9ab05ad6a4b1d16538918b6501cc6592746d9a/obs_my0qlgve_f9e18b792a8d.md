---
type: FileRead
title: Read google-workspace skill daily-brief reference
description: references/daily-brief.md for skill "google-workspace"
resource: agentmemory://observation/obs_my0qlgve_f9e18b792a8d
tags: ["daily brief composition", "Google Calendar integration", "Gmail thread linking", "timezone handling", "action authorization boundaries", "fileread"]
timestamp: 2026-12-23T23:01:21.194812+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

The agent loaded the daily-brief reference for the google-workspace skill, which documents the procedure for composing action-oriented start-of-day or next-day briefs from Gmail and Google Calendar. The reference defines a six-step process with explicit verification criteria and known pitfalls around timezone handling, tentative meetings, and authorization boundaries.

## Facts
- File: references/daily-brief.md, skill: google-workspace, type: .md, read successfully
- Procedure covers 6 steps: resolve day/identity, fetch calendar events, fetch Gmail threads, link mail to meetings, build brief, offer bounded actions
- Brief output order: schedule at a glance, conflicts/tight transitions, meetings requiring prep, urgent mail/deadlines, follow-ups owed by user, waiting on others, data coverage/connector failures
- Pitfalls: mixing account vs machine timezone, hiding all-day commitments, treating tentative as confirmed, single-keyword email-meeting association, creating events without authorization
- Verification requires stated day window, traceable items, no unapproved mutations with read-back of approved writes
- Workflow contributed by Ben Barclay (benbarclay)

## Concepts
- daily brief composition
- Google Calendar integration
- Gmail thread linking
- timezone handling
- action authorization boundaries

## Files
- `references/daily-brief.md`

_Importance: 3 · Confidence: 1_
